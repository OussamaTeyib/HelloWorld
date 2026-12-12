# HelloWorld

[![Build](https://github.com/OussamaTeyib/HelloWorld/actions/workflows/build.yml/badge.svg)](https://github.com/OussamaTeyib/HelloWorld/actions/workflows/build.yml)
[![CodeQL](https://github.com/OussamaTeyib/HelloWorld/actions/workflows/codeql.yml/badge.svg)](https://github.com/OussamaTeyib/HelloWorld/actions/workflows/codeql.yml)

This is a simple Android application written in C that displays **"Hello, world!"** using [raylib](https://github.com/raysan5/raylib).

---

## Getting Started

> [!NOTE]
> This version uses a CMake-only workflow and is only maintained occasionally. For the latest actively maintained version, which uses Gradle and modern Android tools, see [this](https://github.com/OussamaTeyib/HelloWorld).

### Prerequisites

Before you begin, ensure you have the following installed:

- **Java Development Kit (JDK)** — JDK 17 or higher
- **Android SDK** — Build-Tools version 37.0.0 or higher (required for APK signature scheme v3.2 signing)
- **Android NDK** version 28.2.13676358 or newer
- **[Android Manifest Merger](https://github.com/distriqt/android-manifest-merger)**
- **CMake** version 3.25.0 or higher
- **Build system** — Ninja is recommended for faster builds
- **[fd](https://github.com/sharkdp/fd)**
- **zip**

If you plan to create Android App Bundles (AAB) or APK sets, the following must also be installed:

- **AAPT2** — Follow the [official instructions](https://developer.android.com/build/building-cmdline#download_aapt2) to download an AAB-compatible version
- **unzip**
- **bundletool**

> [!IMPORTANT]
> Verify that all required tools are available in your system's `PATH`. For JAR files, ensure wrapper scripts are properly configured.

### Environment Variables

Before building the project, ensure the following environment variables are set:

- **ANDROID_HOME** — Path to the Android SDK installation
- **ANDROID_NDK_HOME** — Path to the Android NDK installation

### Release signing

Release builds are signed with the keys you provide through environment variables. If they are not set, the build falls back to the debug keystore (`~/.android/debug.keystore`), which is created automatically if it doesn't exist. Debug builds always use the debug keystore.

To sign with your own key, set the following environment variables:

- **STORE_FILE** — Path to the keystore
- **STORE_PASSWORD** — Keystore password
- **KEY_ALIAS** — Alias of the key in the keystore
- **KEY_PASSWORD** *(optional)* — Key password (default: **STORE_PASSWORD**)

#### Hybrid signing (APK signature scheme v3.2)

Release builds use hybrid signing with the APK signature scheme v3.2 by default. The APK is signed with three keys, each identified by a signer name:

- **K0** — The classical production key. This is the key configured in the section above.
- **C_K1** — The classical K1 key, linked to K0 through a lineage file.
- **PQC_K1** — The post-quantum K1 key, linked to K0 through a lineage file.

Set these additional variables:

- **KEY_ALIAS_C_K1** — Alias of the classical K1 key
- **KEY_ALIAS_PQC_K1** — Alias of the post-quantum K1 key
- **KEY_LINEAGE_C_K1** — Path to the classical K1 lineage file
- **KEY_LINEAGE_PQC_K1** — Path to the post-quantum K1 lineage file
- **KEY_ALIAS_K0** *(optional)* — Alias of the K0 key (default: **KEY_ALIAS**)

If any required variable is missing, the build falls back to the debug keystore.

##### Per-signer keystores

**STORE_FILE**, **STORE_PASSWORD** and **KEY_PASSWORD** are shared defaults for all signers. To override them for a signer, append its name to the variable, for example `STORE_FILE_C_K1`, `STORE_PASSWORD_PQC_K1` or `KEY_PASSWORD_K0`.

Signer-specific values take precedence over shared ones. A key password defaults to the shared `KEY_PASSWORD`, then to that signer's keystore password.

##### Disabling hybrid signing

To sign with K0 only, configure CMake with `-DENABLE_HYBRID_SIGNING=OFF`. The K0 variables (or the shared ones) are then the only ones required, and the K1 variables and lineage files are ignored.

### Build Instructions

1. **Set up the repository**:

   - Clone the repository and automatically initialize and update all submodules:
  
     ```bash
     git clone --recurse-submodules https://github.com/OussamaTeyib/HelloWorld.git
     ```

   - Switch to the CMake-only workflow:

     ```bash
     git switch legacy
     ```

Then, choose your preferred workflow:

#### Using the Command Line

1. Configure the project using CMake:

   ```bash
   cmake -B <Build-Directory> \
         -G "<Build-System>" \
         [-DCMAKE_BUILD_TYPE=<Build-Type>] \
         [-DABIS="<ABI-List>"] \
         [-DDEBUG_SYMBOLS_LEVEL=<Debug_Symbols_Level>] \
         [-DMIN_SDK=<Min_SDK>] \
         [-DCOMPILE_SDK=<Compile_SDK>] \
         [-DTARGET_SDK=<Target_SDK>] \
         [-DPLATFORM_VERSION=<Platform_Version>] \
         [-DPACKAGE_NAME=<Package_Name>] \
         [-DVERSION_CODE=<Version_Code>] \
         [-DVERSION_NAME=<Version_Name>] \
         [-DOUTPUT_NAME=<Output_Name>] \
         [-DLIB_NAME=<Lib_Name>] \
         [-DUSER=<User>] \
         [-DENABLE_HYBRID_SIGNING=<ON|OFF>]
   ```

   **Explanation of parameters**:
   - `-B <Build-Directory>` — Output directory name (`Build` is recommended)
   - `-G "<Build-System>"` — Generator (e.g., `Ninja`, `Unix Makefiles`)
   - `-DCMAKE_BUILD_TYPE=<Build-Type>` *(optional)* — Build type. Options: `Debug`, `Release`, `RelWithDebInfo`, or `MinSizeRel` (default: `Debug`)
   - `-DABIS="<ABI-List>"` *(optional)* — Target Android ABIs (default: `armeabi-v7a;arm64-v8a;x86;x86_64;riscv64`)
   - `-DDEBUG_SYMBOLS_LEVEL=<Debug_Symbols_Level>` *(optional)* — Level of debug symbols. Options: `FULL` or `SYMBOL_TABLE` (default: `FULL`)
   - `-DMIN_SDK=<Min_SDK>` *(optional)* — Minimum Android API level (default: `21`)
   - `-DCOMPILE_SDK=<Compile_SDK>` *(optional)* — Android API level used for compilation (default: `37`)
   - `-DTARGET_SDK=<Target_SDK>` *(optional)* — Target Android API level (default: `37`)
   - `-DPLATFORM_VERSION=<Platform_Version>` *(optional)* — Android platform version (default: `<Compile_SDK>.2`)
   - `-DPACKAGE_NAME=<Package_Name>` *(optional)* — App package name (default: `com.oussamateyib.helloworld`)
   - `-DVERSION_CODE=<Version_Code>` *(optional)* — App version code (default: `1`)
   - `-DVERSION_NAME=<Version_Name>` *(optional)* — App version name (default: `1.0.0`)
   - `-DOUTPUT_NAME=<Output_Name>` *(optional)* — App output file name (default: `HelloWorld_v<Version_Name>`)
   - `-DLIB_NAME=<Lib_Name>` *(optional)* — Native library name (default: `main`)
   - `-DUSER=<User>` *(optional)* — Installation scope. Options: `current`, `all`, or a specific user ID (default: `current`)
   - `-DENABLE_HYBRID_SIGNING=<ON|OFF>` *(optional)* — Enable or disable hybrid signing (default: `ON`)

   **Build types comparison**:

   | Feature                         | Debug                     | Release                                    | RelWithDebInfo                             | MinSizeRel                                 |
   | ------------------------------- | ------------------------- | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
   | **NDK's CMake toolchain flags** | Standard debug flags      | Standard release flags + debug info        | Standard release flags + debug info        | Size-optimized release flags + debug info  |
   | **Link-time optimization**      | ❌ Disabled               | ✅ Enabled                                 | ✅ Enabled                                 | ✅ Enabled                                 |
   | **Debug symbols stripping**     | ❌ Not stripped           | ✅ Stripped                                | ❌ Not stripped                            | ✅ Stripped                                |
   | **Debug symbols packaging**     | ❌ Not packaged           | ✅ Packaged                                | ❌ Not packaged                            | ✅ Packaged                                |
   | **Manifest merging**            | ✅ Includes debug overlay | ❌ Only main manifest                      | ❌ Only main manifest                      | ❌ Only main manifest                      |
   | **Resource optimization**       | ❌ Disabled               | ✅ Enabled                                 | ✅ Enabled                                 | ✅ Enabled                                 |
   | **APK compression**             | ❌ Standard compression   | ✅ Zopfli compression                      | ✅ Zopfli compression                      | ✅ Zopfli compression                      |
   | **Signing keystore**            | 🔑 Debug keystore         | 🔑 Production keystore (or debug fallback) | 🔑 Production keystore (or debug fallback) | 🔑 Production keystore (or debug fallback) |

2. Build the project:

   > Output files are located in `<Build-Directory>/outputs/`.

   - Generate APKs:

     ```bash
     cmake --build <Build-Directory>
     ```

   - Install an ABI-specific APK on the connected device:

     ```bash
     cmake --build <Build-Directory> --target install_apk_<ABI-Name>
     ```

     > Replace `<ABI-Name>` with one of the configured ABIs.

   - Install the universal APK on the connected device:

     ```bash
     cmake --build <Build-Directory> --target install_apk_universal
     ```

   - Generate an AAB:

     ```bash
     cmake --build <Build-Directory> --target create_aab
     ```

   - Install the AAB on the connected device:

     ```bash
     cmake --build <Build-Directory> --target install_aab
     ```

   - Generate a universal APK set:

     ```bash
     cmake --build <Build-Directory> --target create_apks_universal
     ```

   - Install the universal APK set on the connected device:

     ```bash
     cmake --build <Build-Directory> --target install_apks_universal
     ```

   - Generate an APK set specific to the connected device:

     ```bash
     cmake --build <Build-Directory> --target create_apks_connected_device
     ```

   - Install the connected device's APK set:

     ```bash
     cmake --build <Build-Directory> --target install_apks_connected_device
     ```

   - Clear the application's data on the connected device:

     ```bash
     cmake --build <Build-Directory> --target clear_app_data
     ```

   - Uninstall the app from the connected device:

     ```bash
     cmake --build <Build-Directory> --target uninstall_app
     ```

   - Lint the project:

     ```bash
     cmake --build <Build-Directory> --target lint
     ```

     > Reports are generated in `<Build-Directory>/reports/`.

   - Display the ABIs supported by the connected device:

     ```bash
     cmake --build <Build-Directory> --target check_abis
     ```

   - Stream the application logs from the connected device:

     ```bash
     cmake --build <Build-Directory> --target logcat
     ```

   - Export the connected device specifications to a JSON file:

     ```bash
     cmake --build <Build-Directory> --target export_spec
     ```

   - Clean the project:

     ```bash
     cmake --build <Build-Directory> --target clean
     ```

#### Using Android Studio

This project includes shared **Run Configurations** in the `.run/` directory, allowing you to build and deploy directly from the IDE.

1. **Configure**: Run one of the `Configure (*)` tasks (e.g., `Configure (Debug)`) to generate the `Build` directory with the desired build type.
2. **Build/Install**: Use the `Build` configuration or any target-specific configuration (e.g., `Install_APK_Universal`) to execute CMake targets.

> [!TIP]
> All build and utility configurations are agnostic to the build type; they simply operate on the `Build` directory. Switch build types by running a different `Configure` task.

---

## License

This project is licensed under the [MIT License](LICENSE).
