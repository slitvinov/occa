# Per-kernel wrappers for `runFunction` dispatch

## Problem

`occa::sys::runFunction` dispatches JIT-compiled kernels through

    typedef void (*functionPtr_t)(...);

a variadic function pointer. The generated `runFunction.cpp_codegen`
calls it directly with N args:

    case N:
        f(args[0], ..., args[N-1]);
        break;

This is C/C++ undefined behaviour: the actual kernel is non-variadic, but
the call site treats `f` as variadic. On AArch64 PCS (Linux) variadic and
non-variadic calls happen to use the same register layout, so it works by
coincidence. On Apple arm64 the two ABIs differ (variadic args go on the
stack, non-variadic args go in `x0`-`x7`); the kernel reads garbage from
registers and silently produces wrong output or segfaults.

See `libocca/occa#810`.

## Approach

Have the OKL-to-C++ pass emit a sibling `_wrapper(void **args)` for every
`@kernel` function, and dispatch through that one fixed signature instead
of through the variadic `f`.

Today, OKL emits

    extern "C" void addVectors(const int &entries,
                               const float *a,
                               const float *b,
                               float *ab) { ... }

After this change it would also emit

    extern "C" void addVectors__occa_wrapper(void **args) {
        addVectors(*(const int *)args[0],
                   (const float *)args[1],
                   (const float *)args[2],
                   (float *)args[3]);
    }

`runFunction` becomes a single non-variadic call, no per-arity switch:

    typedef void (*kernelEntry_t)(void **);
    void runKernel(kernelEntry_t f, void **args) { f(args); }

`serial::kernel::run` (and the equivalent `dpcpp` etc. dispatch) does
`dlsym(handle, kernel_name + "__occa_wrapper")` instead of the kernel
name and calls `runKernel` with the prepared args array.

## Why this is the right fix

Standards-conforming on every ABI. No per-arity switch. The wrapper
signature is fixed and known at compile time, so the call site does not
have to guess types. The bug class (UB-in-variadic-typedef) is removed
rather than worked around.

## Touched code paths

1. `src/occa/internal/lang/modes/serial.cpp::serialParser::setupKernel`
   — already turns `@kernel` into `extern "C"` and adds reference
   qualifiers to scalars. After this, also synthesize the wrapper
   function and append it to `kernelSmnt.up`. Mode-specific parsers
   (`dpcpp`, `metal`, `withLauncher`, ...) need the same treatment.

2. `src/occa/internal/utils/sys.hpp` — replace

       typedef void (*functionPtr_t)(...);

   with

       typedef void (*kernelEntry_t)(void **);

   keep `functionPtr_t` for non-kernel uses (dlsym wraps), or rename for
   clarity.

3. `src/occa/internal/utils/sys.cpp::runFunction` — drop the codegen
   switch entirely; one-line call through the new typedef.

4. `scripts/codegen/runFunction.cpp_codegen.in` and
   `scripts/codegen/setup_kernel_operators.py::run_function_from_*`
   — delete (no longer needed).

5. `src/occa/internal/modes/serial/kernel.cpp::run` — change `dlsym`
   target name to `<kernel>__occa_wrapper`. Same for `dpcpp/device.cpp`
   (the three `sys::dlsym(..., kernelName)` sites), and any other mode
   that goes through this path.

6. Kernel cache: cached `.binary` produced by old OCCA does not contain
   the wrapper symbol. Bump the source-cache hash so old entries miss
   and rebuild. (`OCCA_VERSION_STR` change is enough since the cache
   key already includes it.)

## Open points

- Wrapper name suffix (`__occa_wrapper` vs `_wrapper` vs `_main`): only
  needs to be unique against user names. Pick something namespaced.
- Reference args in OKL: the current OKL pass passes scalars by `const
  T&`, so the wrapper has to deref `args[i]` once. Preserve that.
- Modes that don't use `runFunction` at all (CUDA, HIP, OpenCL, Metal):
  unchanged — their dispatch goes through driver APIs that take an
  argument array natively.
- Migration: a feature flag (`OCCA_KERNEL_WRAPPERS=1`) so the new path
  can be tested side-by-side with the old one before flipping.

## Out of scope

- Type-safe wrapper generation (e.g. with libffi-style type descriptors
  per kernel). Could be a follow-up.
- Changing the user-visible `@kernel` ABI. The wrapper is invisible to
  the kernel author; their `@kernel void f(...)` keeps the same
  signature and semantics.
