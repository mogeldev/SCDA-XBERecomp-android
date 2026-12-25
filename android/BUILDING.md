# Build the Android APK

Requires JDK 21, Python 3.11+, Android SDK platform 36, NDK `29.0.14206865`, CMake `3.31.6`, network access, and `ANDROID_HOME` pointing to the SDK.

1. Put your own supported extracted campaign files in `assets/` (`default.xbe`, `Default/`, `Media/`). Supported XBE SHA-1: `91290baf93c2f6ae735a3106c48734665c826d84`.
2. Build the Windows recompiler using the [maintainer instructions](../tools/android-builder/README.md#maintainers).
3. From the repository root, generate the private headers/code required by the Android host, then build:

```bat
out\android-recompiler\compiler\xbe_recomp.exe config\scda_v2.toml
android\gradlew.bat -p android assembleDebug
```

Output: `android/build/outputs/apk/debug/scda-debug.apk`, with **ARM64 + x86_64** runtimes and without embedded game code. Both ABIs are required for future releases; do not restrict a release build with `-Pabi=arm64-v8a`. Published builds are signed with the project's release key; without it in your Gradle properties the APK is debug-signed, which is fine for development. See [release policy](../RELEASING.md).

Gradle automatically runs `tools/on-device-setup/build.py --production --stage-only` to verify and stage the pinned ARM64 and x86_64 compiler/import tools (compiler packages are committed in [`tools/on-device-probe/debs/`](../tools/on-device-probe/debs/README.md)). The runtime is built from current source, not copied from an old APK. Tools and notices are staged under ignored `out/android-tools/`; no private game inputs are staged. After deliberately staging tools yourself, `-PtoolsStaged` skips preparation.

For local single-ABI testing, use `-Pabi=arm64-v8a` or `-Pabi=x86_64`. Both ABIs support on-device compilation; the Windows player builder is retired and no longer released. Builds with `-PtoolsStaged` reuse already staged tools: re-run staging after changing tools or ABIs. For private development only, `-PdevCode` embeds generated game code—**never distribute that APK**. Never commit/share game assets, XBE, generated sources/objects or `libscda_code.so`.

The bundled compiler/toolchain corresponding-source and licensing obligations have been completed for this build; see [toolchain notices](TOOLCHAIN-NOTICES.md). The production-package upgrade/manual-picker checks, low-storage stress and 16-KiB device coverage remain outstanding; the isolated phone-tested workflow is not proof of an upgrade pass.

[Tests](tests/README.md) · [Compiler/import validation](../tools/on-device-setup/README.md) · [Windows builder packaging](../tools/android-builder/README.md#maintainers)
