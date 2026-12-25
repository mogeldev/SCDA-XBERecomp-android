# Pinned Termux packages

Unmodified packages from [Termux](https://packages.termux.dev/apt/termux-main/) for x86_64 and aarch64, kept here because Termux deletes a version once it is replaced. `../packages.json` and `../packages-arm64-v8a.json` pin each file by SHA-256; `path` is where it came from. The `zstd` 1.5.7-1 files were already gone and were recovered from the Internet Archive; they match the hashes pinned before.

To change a version: put the new `.deb` here, delete the old one, update both manifests, and check the licence and source notes below.

## Licences

The build puts the licence texts into the APK, from the packages' `share/doc/` and from `android/licenses/`. See also [TOOLCHAIN-NOTICES.md](../../../android/TOOLCHAIN-NOTICES.md).

- clang, lld, libllvm, libc++: Apache-2.0 with LLVM exceptions
- libffi, libxml2: MIT
- zlib: Zlib
- zstd: BSD-3-Clause or GPL-2.0 (upstream dual licence)
- libiconv: LGPL-2.1 and GPL-3.0. Corresponding source: `libiconv-1.19.1.tar.gz`, unmodified from GNU. Termux build recipe: `libiconv-build.sh`.
