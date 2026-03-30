# iOS SDK for Windows (Theos)

Pre-patched iPhoneOS 16.5 SDK for cross-compiling iOS tweaks on Windows with Theos.

## What's Different

This SDK has Windows-specific fixes that the stock Theos SDK doesn't include:

### Module Build Fixes
- **`usr/include/c++/v1/__threading_support`** — Added `#include <pthread/pthread_impl.h>` before `<pthread.h>` to fix `_PTHREAD_MUTEX_SIG_init` undefined in module `std` builds
- **`usr/include/c++/v1/module.modulemap`** — Added `use Darwin; use Darwin.POSIX.pthread` to module `std` so libc++ threading support resolves correctly
- **`usr/include/simd/module.modulemap`** — Added `use _Builtin_intrinsics` so `arm_neon.h` is found during module builds

### Missing Library Symlinks
Created unversioned `.tbd` copies for libraries that only had versioned names:

| Missing | Source |
|---------|--------|
| `libarchive.tbd` | `libarchive.2.tbd` |
| `libbsm.tbd` | `libbsm.0.tbd` |
| `libbz2.1.tbd` | `libbz2.1.0.tbd` |
| `libcharset.tbd` | `libcharset.1.tbd` |
| `libCRFSuite0.tbd` | `libCRFSuite0.12.tbd` |
| `libedit.tbd` | `libedit.3.tbd` |
| `libexslt.tbd` | `libexslt.0.tbd` |
| `libform.5.tbd` | `libform.5.4.tbd` |
| `libiconv.tbd` | `libiconv.2.tbd` |
| `libmenu.5.tbd` | `libmenu.5.4.tbd` |
| `libpanel.5.tbd` | `libpanel.5.4.tbd` |
| `libutil1.tbd` | `libutil1.0.tbd` |
| `libc++.tbd` | `libc++.1.tbd` |

### Generated Umbrella Headers
Created missing umbrella headers for frameworks that were stripped in the Theos SDK distribution:
- `CoreAudio.h`, `CoreTelephony.h`, `IOSurface.h`, `OpenGLES.h`

## Install

### Automatic (with theos-windows installer)
The [theos-windows](https://github.com/Leeksov/theos-windows) installer uses this SDK automatically.

### Manual
```bash
cd $THEOS/sdks
curl -L https://github.com/Leeksov/theos-sdk-windows/releases/latest/download/iPhoneOS16.5-windows.sdk.tar.gz | tar xz
```

## Why Not the Stock SDK?

Clang on Windows has a bug where it computes the resource directory path with backslashes (`C:\Users\...`), but the module resolver expects forward slashes. This causes cascading failures when building Clang modules:

1. `_Builtin_intrinsics` module can't be found (backslash in resource-dir path)
2. `std` module fails because libc++ `__threading_support` includes `<pthread.h>` in module context, but `pthread_impl.h` macros aren't visible through module isolation
3. Framework modules that depend on `simd` (MetalKit, ModelIO, SceneKit) all fail

These issues don't exist on macOS/Linux because:
- macOS clang uses forward slashes natively
- Linux toolchains don't build iOS-specific modules

## Base SDK
- **Source**: iPhoneOS 16.5 SDK from Theos
- **Architecture**: arm64 (armv7/armv7s .tbd stubs preserved)
- **Frameworks**: 197 public + 1742 private
- **TBD files**: 2734 total
