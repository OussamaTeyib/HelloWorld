# Minimum required CMake version for this project
cmake_minimum_required(VERSION 3.25.0)

# Define the project name and version
project(HelloWorld VERSION 1.0.0 LANGUAGES NONE)

# Set default build type to Debug if none specified
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE "Debug" CACHE STRING "Build type (default Debug)" FORCE)
endif()

# Verify that ANDROID_HOME is set
if(DEFINED ENV{ANDROID_HOME})
  set(ANDROID_HOME "$ENV{ANDROID_HOME}")
else()
  message(FATAL_ERROR "Environment variable ANDROID_HOME is not set. Please set it to proceed.")
endif()

# Verify that ANDROID_NDK_HOME is set
if(DEFINED ENV{ANDROID_NDK_HOME})
  set(ANDROID_NDK_HOME "$ENV{ANDROID_NDK_HOME}")
else()
  message(FATAL_ERROR "Environment variable ANDROID_NDK_HOME is not set. Please set it to proceed.")
endif()

# Target Android ABIs
if(DEFINED ABIS)
  set(APP_TARGET_ABIS ${ABIS})
else()
  set(APP_TARGET_ABIS "armeabi-v7a;arm64-v8a;x86;x86_64;riscv64" CACHE STRING "Target Android ABIs")
endif()

# Debug symbols level
if(DEFINED DEBUG_SYMBOLS_LEVEL)
  set(APP_DEBUG_SYMBOLS_LEVEL ${DEBUG_SYMBOLS_LEVEL})
else()
  set(APP_DEBUG_SYMBOLS_LEVEL "FULL" CACHE STRING "Debug symbols level")
endif()

# Enable link-time optimization for release builds
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
  set(APP_LTO OFF)
else()
  set(APP_LTO ON)
endif()

# Enable hybrid signing for release builds
option(ENABLE_HYBRID_SIGNING "Use hybrid signing for release builds when credentials are available" ON)

# Minimum SDK version
if(DEFINED MIN_SDK)
  set(APP_MIN_SDK ${MIN_SDK})
else()
  set(APP_MIN_SDK "21" CACHE STRING "Minimum SDK version")
endif()

# Compile SDK version
if(DEFINED COMPILE_SDK)
  set(APP_COMPILE_SDK ${COMPILE_SDK})
else()
  set(APP_COMPILE_SDK "37" CACHE STRING "Compile SDK version")
endif()

# Target SDK version
if(DEFINED TARGET_SDK)
  set(APP_TARGET_SDK ${TARGET_SDK})
else()
  set(APP_TARGET_SDK "37" CACHE STRING "Target SDK version")
endif()

# Platform file version
if(DEFINED PLATFORM_VERSION)
  set(APP_PLATFORM_VERSION ${PLATFORM_VERSION})
else()
  set(APP_PLATFORM_VERSION "${APP_COMPILE_SDK}.2" CACHE STRING "Platform file version")
endif()

# App version code
if(DEFINED VERSION_CODE)
  set(APP_VERSION_CODE ${VERSION_CODE})
else()
  set(APP_VERSION_CODE "1" CACHE STRING "App version code")
endif()

# App version name
if(DEFINED VERSION_NAME)
  set(APP_VERSION_NAME ${VERSION_NAME})
else()
  set(APP_VERSION_NAME "${PROJECT_VERSION}" CACHE STRING "App version name")
endif()

# App output file name
if(DEFINED OUTPUT_NAME)
  set(APP_OUTPUT_NAME ${OUTPUT_NAME})
else()
  set(APP_OUTPUT_NAME "${PROJECT_NAME}_v${APP_VERSION_NAME}" CACHE STRING "App output file name")
endif()

# App package name
if(DEFINED PACKAGE_NAME)
  set(APP_PACKAGE_NAME ${PACKAGE_NAME})
else()
  set(APP_PACKAGE_NAME "com.oussamateyib.helloworld" CACHE STRING "App package name")
endif()

# Native library name
if(DEFINED LIB_NAME)
  set(APP_LIB_NAME ${LIB_NAME})
else()
  set(APP_LIB_NAME "main" CACHE STRING "Native library name")
endif()

# Target user for APK installation
if(DEFINED USER)
  set(DEVICE_USER ${USER})
else()
  set(DEVICE_USER "current" CACHE STRING "Target user for APK installation")
endif()

# Define output directories for APKs, AABs, and intermediate files
set(APP_INTERM_DIR "intermediates")
set(APP_OUTPUT_DIR "outputs")
set(APP_REPORT_DIR "reports")
file(MAKE_DIRECTORY "${CMAKE_BINARY_DIR}/${APP_INTERM_DIR}")
file(MAKE_DIRECTORY "${CMAKE_BINARY_DIR}/${APP_OUTPUT_DIR}")
file(MAKE_DIRECTORY "${CMAKE_BINARY_DIR}/${APP_REPORT_DIR}")

# Include the ExternalProject module
include(ExternalProject)

# Build the native library for each ABI
foreach(ABI IN LISTS APP_TARGET_ABIS)
  externalproject_add(${APP_LIB_NAME}_${ABI}
    SOURCE_DIR "${CMAKE_SOURCE_DIR}/app/src/main/c"
    BINARY_DIR "${CMAKE_BINARY_DIR}/lib/${ABI}"
    CMAKE_ARGS -DCMAKE_TOOLCHAIN_FILE=${ANDROID_NDK_HOME}/build/cmake/android.toolchain.cmake
               -DANDROID_ABI=${ABI}
               -DANDROID_PLATFORM=${APP_MIN_SDK}
               -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
               -DCMAKE_C_STANDARD=23
               -DCMAKE_C_EXTENSIONS=OFF
               -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=${APP_LTO}
               -DPLATFORM=Android
               -DBUILD_EXAMPLES=OFF
               -DAPP_LIB_NAME=${APP_LIB_NAME}.unstripped
    BUILD_BYPRODUCTS "lib/${ABI}/lib${APP_LIB_NAME}.unstripped.so"
    BUILD_ALWAYS 1
    INSTALL_COMMAND ""
  )
endforeach()

# Strip debug symbols
foreach(ABI IN LISTS APP_TARGET_ABIS)
  if(CMAKE_BUILD_TYPE STREQUAL "Release" OR CMAKE_BUILD_TYPE STREQUAL "MinSizeRel")
    add_custom_command(
      OUTPUT "lib/${ABI}/lib${APP_LIB_NAME}.so"
      COMMAND llvm-strip --strip-unneeded
              -o "lib/${ABI}/lib${APP_LIB_NAME}.so"
              "lib/${ABI}/lib${APP_LIB_NAME}.unstripped.so" 
      DEPENDS "lib/${ABI}/lib${APP_LIB_NAME}.unstripped.so"
      COMMENT "Stripping debug symbols (${ABI})"
    )
  else()
    # Do nothing
    add_custom_command(
      OUTPUT "lib/${ABI}/lib${APP_LIB_NAME}.so"
      COMMAND ${CMAKE_COMMAND} -E copy
              "lib/${ABI}/lib${APP_LIB_NAME}.unstripped.so"
              "lib/${ABI}/lib${APP_LIB_NAME}.so"
      DEPENDS "lib/${ABI}/lib${APP_LIB_NAME}.unstripped.so"
      COMMENT "Copying unstripped library (${ABI})"
    )
  endif()
  add_custom_target(strip_debug_symbols_${ABI} ALL DEPENDS "lib/${ABI}/lib${APP_LIB_NAME}.so")
endforeach()

# Extract and package debug symbols in release builds
if(CMAKE_BUILD_TYPE STREQUAL "Release" OR CMAKE_BUILD_TYPE STREQUAL "MinSizeRel")
  set(APP_EXTRACTED_DEBUG_SYMBOLS "")
  # Full debug information extraction
  if(APP_DEBUG_SYMBOLS_LEVEL STREQUAL "FULL")
    foreach(ABI IN LISTS APP_TARGET_ABIS)
      add_custom_command(
        OUTPUT "lib/${ABI}/lib${APP_LIB_NAME}.so.dbg"
        COMMAND llvm-objcopy --only-keep-debug
                "lib/${ABI}/lib${APP_LIB_NAME}.unstripped.so"
                "lib/${ABI}/lib${APP_LIB_NAME}.so.dbg"
        DEPENDS "lib/${ABI}/lib${APP_LIB_NAME}.unstripped.so"
        COMMENT "Extracting debug symbols (${ABI})"
      )
      add_custom_target(extract_debug_symbols_${ABI} ALL DEPENDS "lib/${ABI}/lib${APP_LIB_NAME}.so.dbg")

      list(APPEND APP_EXTRACTED_DEBUG_SYMBOLS "lib/${ABI}/lib${APP_LIB_NAME}.so.dbg")
    endforeach()
  elseif(APP_DEBUG_SYMBOLS_LEVEL STREQUAL "SYMBOL_TABLE")
    # Strip down to symbol table only
    foreach(ABI IN LISTS APP_TARGET_ABIS)
      add_custom_command(
        OUTPUT "lib/${ABI}/lib${APP_LIB_NAME}.so.sym"
        COMMAND llvm-objcopy --strip-debug
                "lib/${ABI}/lib${APP_LIB_NAME}.unstripped.so"
                "lib/${ABI}/lib${APP_LIB_NAME}.so.sym"
        DEPENDS "lib/${ABI}/lib${APP_LIB_NAME}.unstripped.so"
        COMMENT "Extracting debug symbols (${ABI})"
      )
      add_custom_target(extract_debug_symbols_${ABI} ALL DEPENDS "lib/${ABI}/lib${APP_LIB_NAME}.so.sym")

      list(APPEND APP_EXTRACTED_DEBUG_SYMBOLS "lib/${ABI}/lib${APP_LIB_NAME}.so.sym")
    endforeach()
  endif()

  # Package all extracted debug symbols into a single zip archive
  add_custom_command(
    OUTPUT "${APP_OUTPUT_DIR}/native-debug-symbols.zip"
    COMMAND zip
            -r "${APP_OUTPUT_DIR}/native-debug-symbols.zip"
            ${APP_EXTRACTED_DEBUG_SYMBOLS}
    DEPENDS ${APP_EXTRACTED_DEBUG_SYMBOLS}
    COMMENT "Packaging extracted debug symbols"
  )
  add_custom_target(package_debug_symbols ALL DEPENDS "${APP_OUTPUT_DIR}/native-debug-symbols.zip") 
endif()

# Collect all ABI-specific shared libraries into a single list
set(APP_ALL_SHARED_LIBS "")
foreach(ABI IN LISTS APP_TARGET_ABIS)
  list(APPEND APP_ALL_SHARED_LIBS "lib/${ABI}/lib${APP_LIB_NAME}.so")
endforeach()

# Get the number of target ABIs
list(LENGTH APP_TARGET_ABIS ABI_COUNT)
# If more than one ABI is targeted, create a fat APK
if(ABI_COUNT GREATER 1)
    list(APPEND APP_TARGET_ABIS "universal")
endif()

# Set up the manifest file
if(NOT CMAKE_BUILD_TYPE STREQUAL "Debug")
  add_custom_command(
    OUTPUT "${APP_INTERM_DIR}/AndroidManifest.xml"
    COMMAND manifest-merger
            --main "${CMAKE_SOURCE_DIR}/app/src/main/AndroidManifest.xml"
            --property PACKAGE=${APP_PACKAGE_NAME}
            --property VERSION_CODE=${APP_VERSION_CODE}
            --property VERSION_NAME=${APP_VERSION_NAME}
            --property MIN_SDK_VERSION=${APP_MIN_SDK}
            --property TARGET_SDK_VERSION=${APP_TARGET_SDK}
            --out "${APP_INTERM_DIR}/AndroidManifest.xml"
    DEPENDS "${CMAKE_SOURCE_DIR}/app/src/main/AndroidManifest.xml"
    COMMENT "Merging main manifest"
  )
else()
  # Merge the main manifest with debug-specific overlay
  add_custom_command(
    OUTPUT "${APP_INTERM_DIR}/AndroidManifest.xml"
    COMMAND manifest-merger
            --main "${CMAKE_SOURCE_DIR}/app/src/main/AndroidManifest.xml"
            --overlays "${CMAKE_SOURCE_DIR}/app/src/debug/AndroidManifest.xml"
            --property PACKAGE=${APP_PACKAGE_NAME}
            --property VERSION_CODE=${APP_VERSION_CODE}
            --property VERSION_NAME=${APP_VERSION_NAME}
            --property MIN_SDK_VERSION=${APP_MIN_SDK}
            --property TARGET_SDK_VERSION=${APP_TARGET_SDK}
            --out "${APP_INTERM_DIR}/AndroidManifest.xml"
    DEPENDS "${CMAKE_SOURCE_DIR}/app/src/main/AndroidManifest.xml"
            "${CMAKE_SOURCE_DIR}/app/src/debug/AndroidManifest.xml"
    COMMENT "Merging main and debug manifests"
  )
endif()
add_custom_target(merge_manifest ALL DEPENDS "${APP_INTERM_DIR}/AndroidManifest.xml")

# Define resource directories
set(APP_RES_DIR "${CMAKE_SOURCE_DIR}/app/src/main/res")
set(APP_COMPILED_RES_DIR "${CMAKE_BINARY_DIR}/${APP_INTERM_DIR}/compiled_res")

# Collect all resource files and convert paths to native format (required by aapt2)
file(GLOB_RECURSE _raw_APP_RES_FILES CONFIGURE_DEPENDS "${APP_RES_DIR}/*")
set(APP_RES_FILES "")
foreach(_raw_app_res_file IN LISTS _raw_APP_RES_FILES)
  file(TO_NATIVE_PATH "${_raw_app_res_file}" app_res_file)
  list(APPEND APP_RES_FILES "${app_res_file}")
endforeach()

# Compile and link resource files
add_custom_command(
  OUTPUT "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.ap_"
  COMMAND ${CMAKE_COMMAND} -E make_directory "${APP_COMPILED_RES_DIR}"
  COMMAND aapt2 compile
          ${APP_RES_FILES}
          -o "${APP_COMPILED_RES_DIR}"
  COMMAND fd
          . "${APP_COMPILED_RES_DIR}"
          -I -tf -e flat
          --exec-batch aapt2 link
          -o "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.ap_"
          --manifest "${APP_INTERM_DIR}/AndroidManifest.xml"
          -I "${ANDROID_HOME}/platforms/android-${APP_PLATFORM_VERSION}/android.jar"
  DEPENDS ${APP_RES_FILES}
          "${APP_INTERM_DIR}/AndroidManifest.xml"
          "${ANDROID_HOME}/platforms/android-${APP_PLATFORM_VERSION}/android.jar"
  COMMENT "Linking resources and manifest"
)
add_custom_target(link_res ALL DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.ap_")

# Optimize linked resources
if(NOT CMAKE_BUILD_TYPE STREQUAL "Debug")
  add_custom_command(
    OUTPUT "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.optimized.ap_"
    COMMAND aapt2 optimize
            -o "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.optimized.ap_"
            --enable-sparse-encoding
            --collapse-resource-names
            --shorten-resource-paths
            "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.ap_"
    DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.ap_"
    COMMENT "Optimizing linked resources"
  )
else()
  # Do nothing
  add_custom_command(
    OUTPUT "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.optimized.ap_"
    COMMAND ${CMAKE_COMMAND} -E copy
            "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.ap_"
            "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.optimized.ap_"
    DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.ap_"
    COMMENT "Copying unoptimized linked resources"
  )
endif()
add_custom_target(optimize_res ALL DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.optimized.ap_")  

# Add compiled code to produce APK packages
foreach(ABI IN LISTS APP_TARGET_ABIS)
  # For ABI-specific APKs, add ABI-specific shared library
  if(NOT ABI STREQUAL "universal")
    add_custom_command(
      OUTPUT "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.unaligned.apk"
      COMMAND ${CMAKE_COMMAND} -E copy
              "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.optimized.ap_"
              "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.unaligned.apk"
      COMMAND zip
              -u "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.unaligned.apk"
              "lib/${ABI}/lib${APP_LIB_NAME}.so"
      DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.optimized.ap_"
              "lib/${ABI}/lib${APP_LIB_NAME}.so"
    )
  else()
    # For the universal APK, add all shared libraries
    add_custom_command(
      OUTPUT "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.unaligned.apk"
      COMMAND ${CMAKE_COMMAND} -E copy
              "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.optimized.ap_"
              "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.unaligned.apk"
      COMMAND zip
              -u "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.unaligned.apk"
              ${APP_ALL_SHARED_LIBS}
      DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.optimized.ap_"
              ${APP_ALL_SHARED_LIBS}
    )
  endif()
  add_custom_target(create_apk_${ABI} ALL
    DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.unaligned.apk"
    COMMENT "Creating APK package (${ABI})"
  )
endforeach()

# Align the APK packages for optimized installation
foreach(ABI IN LISTS APP_TARGET_ABIS)
  # For release builds, recompress using Zopfli
  if(NOT CMAKE_BUILD_TYPE STREQUAL "Debug") 
    add_custom_command(
      OUTPUT "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.aligned.apk"
      COMMAND zipalign
              -f -P 16 -z 4
              "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.unaligned.apk"
              "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.aligned.apk"
      DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.unaligned.apk"
      COMMENT "Aligning recompressed APK package (${ABI})"
    )
  else()
    add_custom_command(
      OUTPUT "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.aligned.apk"
      COMMAND zipalign
              -f -P 16 4
              "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.unaligned.apk"
              "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.aligned.apk"
      DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.unaligned.apk"
      COMMENT "Aligning APK package (${ABI})"
    )
  endif()
  add_custom_target(align_apk_${ABI} ALL DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.aligned.apk")
endforeach()

set(APP_USE_PRODUCTION_SIGNING OFF)
set(APP_USE_HYBRID_SIGNING OFF)

# For release builds, use credentials from environment variables if provided
if(NOT CMAKE_BUILD_TYPE STREQUAL "Debug")
  set(APP_USE_PRODUCTION_SIGNING ON)

  if(ENABLE_HYBRID_SIGNING)
    set(REQUIRED_SIGNING_ENV_VARS
      KEY_ALIAS_K0
      KEY_ALIAS_C_K1
      KEY_ALIAS_PQC_K1
      KEY_LINEAGE_C_K1
      KEY_LINEAGE_PQC_K1
    )
    set(SIGNERS K0 C_K1 PQC_K1)
  else()
    set(REQUIRED_SIGNING_ENV_VARS KEY_ALIAS_K0)
    set(SIGNERS K0)
  endif()

  # Check if all required signing environment variables are defined
  foreach(ENV_VAR IN LISTS REQUIRED_SIGNING_ENV_VARS)
    if(NOT DEFINED ENV{${ENV_VAR}})
      set(APP_USE_PRODUCTION_SIGNING OFF)
    endif()
  endforeach()

  # Check if signing credentials are provided for each signer
  foreach(SIGNER IN LISTS SIGNERS)
    foreach(CREDENTIAL STORE_FILE STORE_PASSWORD)
      set(SIGNER_ENV_VAR "${CREDENTIAL}_${SIGNER}")
      if(DEFINED ENV{${SIGNER_ENV_VAR}})
        set(APP_${CREDENTIAL}_${SIGNER} "$ENV{${SIGNER_ENV_VAR}}")
      elseif(DEFINED ENV{${CREDENTIAL}})
        set(APP_${CREDENTIAL}_${SIGNER} "$ENV{${CREDENTIAL}}")
      else()
        set(APP_USE_PRODUCTION_SIGNING OFF)
      endif()
    endforeach()

    set(SIGNER_KEY_PASSWORD_ENV_VAR "KEY_PASSWORD_${SIGNER}")
    set(SIGNER_STORE_PASSWORD_VAR "APP_STORE_PASSWORD_${SIGNER}")
    if(DEFINED ENV{${SIGNER_KEY_PASSWORD_ENV_VAR}})
      set(APP_KEY_PASSWORD_${SIGNER} "$ENV{${SIGNER_KEY_PASSWORD_ENV_VAR}}")
    elseif(DEFINED ENV{KEY_PASSWORD})
      set(APP_KEY_PASSWORD_${SIGNER} "$ENV{KEY_PASSWORD}")
    elseif(DEFINED ${SIGNER_STORE_PASSWORD_VAR})
      set(APP_KEY_PASSWORD_${SIGNER} "${${SIGNER_STORE_PASSWORD_VAR}}")
    endif()
  endforeach()

  if(APP_USE_PRODUCTION_SIGNING)
    set(APP_KEY_ALIAS_K0 "$ENV{KEY_ALIAS_K0}")

    if(ENABLE_HYBRID_SIGNING)
      set(APP_USE_HYBRID_SIGNING ON)
      set(APP_KEY_ALIAS_C_K1 "$ENV{KEY_ALIAS_C_K1}")
      set(APP_KEY_ALIAS_PQC_K1 "$ENV{KEY_ALIAS_PQC_K1}")
      set(APP_KEY_LINEAGE_C_K1 "$ENV{KEY_LINEAGE_C_K1}")
      set(APP_KEY_LINEAGE_PQC_K1 "$ENV{KEY_LINEAGE_PQC_K1}")
    endif()
  else()
    message(STATUS "Release signing environment variables are incomplete; using the debug keystore.")
  endif()
endif()

# Set up the debug keystore for debug builds or when production credentials are not available
if(CMAKE_BUILD_TYPE STREQUAL "Debug" OR NOT APP_USE_PRODUCTION_SIGNING)
  # Determine the user's home directory based on platform
  if(WIN32)
    set(USER_HOME "$ENV{USERPROFILE}")
  else()
    set(USER_HOME "$ENV{HOME}")
  endif()

  # Use SDK debug keystore
  set(APP_STORE_FILE_K0 "${USER_HOME}/.android/debug.keystore")
  set(APP_STORE_PASSWORD_K0 "android")
  set(APP_KEY_PASSWORD_K0 "android")
  set(APP_KEY_ALIAS_K0 "androiddebugkey")

  # Create the keystore if it doesn't exist
  if(NOT EXISTS "${APP_STORE_FILE_K0}")
    execute_process(
      COMMAND ${CMAKE_COMMAND} -E make_directory "${USER_HOME}/.android"
      COMMAND keytool
              -genkeypair
              -keystore "${APP_STORE_FILE_K0}"
              -storepass "${APP_STORE_PASSWORD_K0}"
              -alias "${APP_KEY_ALIAS_K0}"
              -keypass "${APP_KEY_PASSWORD_K0}"
              -dname "CN=Android Debug,O=Android,C=US"
              -keyalg RSA
              -keysize 2048
              -validity 10000
    )
  endif()
endif()

# For release builds, use v3.2 signature scheme to sign APK packages
if(APP_USE_HYBRID_SIGNING)
  foreach(ABI IN LISTS APP_TARGET_ABIS)
    add_custom_command(
      OUTPUT "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_${ABI}.apk"
             "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_${ABI}.apk.idsig"
      COMMAND apksigner sign
              --ks "${APP_STORE_FILE_K0}" --ks-pass pass:"${APP_STORE_PASSWORD_K0}"
              --ks-key-alias "${APP_KEY_ALIAS_K0}" --key-pass pass:"${APP_KEY_PASSWORD_K0}"
              --next-signer --ks "${APP_STORE_FILE_C_K1}" --ks-pass pass:"${APP_STORE_PASSWORD_C_K1}"
              --ks-key-alias "${APP_KEY_ALIAS_C_K1}" --key-pass pass:"${APP_KEY_PASSWORD_C_K1}"
              --signer-lineage "${APP_KEY_LINEAGE_C_K1}" --hybrid-signer-role classical
              --next-signer --ks "${APP_STORE_FILE_PQC_K1}" --ks-pass pass:"${APP_STORE_PASSWORD_PQC_K1}"
              --ks-key-alias "${APP_KEY_ALIAS_PQC_K1}" --key-pass pass:"${APP_KEY_PASSWORD_PQC_K1}"
              --signer-lineage "${APP_KEY_LINEAGE_PQC_K1}" --hybrid-signer-role pqc
              --out "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_${ABI}.apk"
              "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.aligned.apk"
      DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.aligned.apk"
      COMMENT "Signing APK package (${ABI})"
    )
    add_custom_target(sign_apk_${ABI} ALL DEPENDS "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_${ABI}.apk")
  endforeach()
# For debug builds, use debug keystore
else()
  foreach(ABI IN LISTS APP_TARGET_ABIS)
    add_custom_command(
      OUTPUT "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_${ABI}.apk"
             "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_${ABI}.apk.idsig"
      COMMAND apksigner sign
              --ks "${APP_STORE_FILE_K0}" --ks-pass pass:"${APP_STORE_PASSWORD_K0}"
              --ks-key-alias "${APP_KEY_ALIAS_K0}" --key-pass pass:"${APP_KEY_PASSWORD_K0}"
              --out "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_${ABI}.apk"
              "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.aligned.apk"
      DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_${ABI}.aligned.apk"
      COMMENT "Signing APK package (${ABI})"
    )
    add_custom_target(sign_apk_${ABI} ALL DEPENDS "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_${ABI}.apk")
  endforeach()
endif()

# Install the APK packages on the connected device
foreach(ABI IN LISTS APP_TARGET_ABIS)
  add_custom_target(install_apk_${ABI}
    COMMAND adb install
            -t -d
            --user ${DEVICE_USER}
            "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_${ABI}.apk"
    DEPENDS "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_${ABI}.apk"
    COMMENT "Installing APK package (${ABI})"
  )
endforeach()

# Create an Android App Bundle (AAB) from linked resources and native libraries
add_custom_command(
  OUTPUT "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.proto-format.optimized.ap_"
         "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.zip"
         "${APP_INTERM_DIR}/manifest/AndroidManifest.xml"
         "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.unsigned.aab"
         "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}.aab"
  # Convert linked resources to Protocol Buffers format
  COMMAND aapt2 convert
          -o "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.proto-format.optimized.ap_"
          --output-format proto
          "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.optimized.ap_"
  # Create the zip archive expected by bundeltool
  COMMAND ${CMAKE_COMMAND} -E copy
          "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.proto-format.optimized.ap_"
          "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.zip"
  # Move the manifest to its expected location within the archive
  COMMAND ${CMAKE_COMMAND} -E make_directory "${APP_INTERM_DIR}/manifest"
  COMMAND unzip
          -o "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.zip"
          -d "${APP_INTERM_DIR}/manifest"
          "AndroidManifest.xml"
  COMMAND zip
          -d "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.zip"
          "AndroidManifest.xml"
  COMMAND ${CMAKE_COMMAND} -E chdir "${APP_INTERM_DIR}" zip
          -u "${APP_OUTPUT_NAME}.zip"
          "manifest/AndroidManifest.xml"
  # Add native shared libraries to the archive
  COMMAND zip
          -u "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.zip"
          ${APP_ALL_SHARED_LIBS}
  # Build the AAB bundle from the archive
  COMMAND bundletool build-bundle
          --modules="${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.zip"
          --output="${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.unsigned.aab"
          --overwrite
  # Sign the AAB bundle
  COMMAND jarsigner
          -keystore "${APP_STORE_FILE_K0}" -storepass "${APP_STORE_PASSWORD_K0}"
          -keypass "${APP_KEY_PASSWORD_K0}"
          -signedjar "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}.aab"
          "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.unsigned.aab"
          "${APP_KEY_ALIAS_K0}"
  DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}.binary-format.optimized.ap_"
          ${APP_ALL_SHARED_LIBS}
  COMMENT "Creating AAB bundle"
)
add_custom_target(create_aab DEPENDS "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}.aab")

# Ensure debug symbols are generated along with the bundle in release builds
if(CMAKE_BUILD_TYPE STREQUAL "Release" OR CMAKE_BUILD_TYPE STREQUAL "MinSizeRel")
  add_dependencies(create_aab package_debug_symbols) 
endif()

# Install the AAB bundle
add_custom_target(install_aab
  COMMENT "Installing AAB bundle"
)
add_dependencies(install_aab install_apks_connected_device)

# Create a universal APK set
if(APP_USE_HYBRID_SIGNING)
  add_custom_command(
    OUTPUT "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_universal.unsigned.apks"
           "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_universal.apks"
    # Build the universal APK set from the AAB bundle
    COMMAND bundletool build-apks
            --bundle="${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}.aab"
            --output="${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_universal.unsigned.apks"
            --overwrite
    # Unzip the APK set
    COMMAND ${CMAKE_COMMAND} -E remove_directory "${APP_INTERM_DIR}/apk_set/universal"
    COMMAND ${CMAKE_COMMAND} -E make_directory "${APP_INTERM_DIR}/apk_set/universal"
    COMMAND unzip -q
            "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_universal.unsigned.apks"
            -d "${APP_INTERM_DIR}/apk_set/universal"
    # Align all APKs in the set
    COMMAND fd
            . "${APP_INTERM_DIR}/apk_set/universal"
            -I -tf -e apk
            -x zipalign -f -P 16 4 {} {.}.aligned.apk
    # Sign all APKs in the set
    COMMAND fd
            . "${APP_INTERM_DIR}/apk_set/universal"
            -I -tf -e apk -E '*aligned.apk'
            -x apksigner sign
            --ks "${APP_STORE_FILE_K0}" --ks-pass pass:"${APP_STORE_PASSWORD_K0}"
            --ks-key-alias "${APP_KEY_ALIAS_K0}" --key-pass pass:"${APP_KEY_PASSWORD_K0}"
            --next-signer --ks "${APP_STORE_FILE_C_K1}" --ks-pass pass:"${APP_STORE_PASSWORD_C_K1}"
            --ks-key-alias "${APP_KEY_ALIAS_C_K1}" --key-pass pass:"${APP_KEY_PASSWORD_C_K1}"
            --signer-lineage "${APP_KEY_LINEAGE_C_K1}" --hybrid-signer-role classical
            --next-signer --ks "${APP_STORE_FILE_PQC_K1}" --ks-pass pass:"${APP_STORE_PASSWORD_PQC_K1}"
            --ks-key-alias "${APP_KEY_ALIAS_PQC_K1}" --key-pass pass:"${APP_KEY_PASSWORD_PQC_K1}"
            --signer-lineage "${APP_KEY_LINEAGE_PQC_K1}" --hybrid-signer-role pqc
            --v4-signing-enabled false
            --out {}
            {.}.aligned.apk
    # Zip the signed APKs into a single APK set
    COMMAND ${CMAKE_COMMAND} -E remove -f "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_universal.apks"
    COMMAND ${CMAKE_COMMAND} -E chdir "${APP_INTERM_DIR}/apk_set/universal"
            zip -q -0 -r "${CMAKE_BINARY_DIR}/${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_universal.apks" . -x '*aligned.apk'
    DEPENDS "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}.aab"
    COMMENT "Creating universal APK set"
  )
else()
  add_custom_command(
    OUTPUT "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_universal.apks"
    COMMAND bundletool build-apks
            --bundle="${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}.aab"
            --output="${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_universal.apks"
            --ks "${APP_STORE_FILE_K0}" --ks-pass pass:"${APP_STORE_PASSWORD_K0}"
            --ks-key-alias "${APP_KEY_ALIAS_K0}" --key-pass pass:"${APP_KEY_PASSWORD_K0}"
            --overwrite
    DEPENDS "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}.aab"
    COMMENT "Creating universal APK set"
)
endif()
add_custom_target(create_apks_universal DEPENDS "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_universal.apks")

# Create an APK set specific to the connected device
if(APP_USE_HYBRID_SIGNING)
  add_custom_command(
    OUTPUT "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_connected_device.unsigned.apks"
           "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_connected_device.apks"
    # Build the connected device APK set from the AAB bundle
    COMMAND bundletool build-apks
            --bundle="${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}.aab"
            --output="${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_connected_device.unsigned.apks"
            --connected-device
            --overwrite
    # Unzip the APK set
    COMMAND ${CMAKE_COMMAND} -E remove_directory "${APP_INTERM_DIR}/apk_set/connected_device"
    COMMAND ${CMAKE_COMMAND} -E make_directory "${APP_INTERM_DIR}/apk_set/connected_device"
    COMMAND unzip -q
            "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_connected_device.unsigned.apks"
            -d "${APP_INTERM_DIR}/apk_set/connected_device"
    # Align all APKs in the set
    COMMAND fd
            . "${APP_INTERM_DIR}/apk_set/connected_device"
            -I -tf -e apk
            -x zipalign -f -P 16 4 {} {.}.aligned.apk
    # Sign all APKs in the set
    COMMAND fd
            . "${APP_INTERM_DIR}/apk_set/connected_device"
            -I -tf -e apk -E '*aligned.apk'
            -x apksigner sign
            --ks "${APP_STORE_FILE_K0}" --ks-pass pass:"${APP_STORE_PASSWORD_K0}"
            --ks-key-alias "${APP_KEY_ALIAS_K0}" --key-pass pass:"${APP_KEY_PASSWORD_K0}"
            --next-signer --ks "${APP_STORE_FILE_C_K1}" --ks-pass pass:"${APP_STORE_PASSWORD_C_K1}"
            --ks-key-alias "${APP_KEY_ALIAS_C_K1}" --key-pass pass:"${APP_KEY_PASSWORD_C_K1}"
            --signer-lineage "${APP_KEY_LINEAGE_C_K1}" --hybrid-signer-role classical
            --next-signer --ks "${APP_STORE_FILE_PQC_K1}" --ks-pass pass:"${APP_STORE_PASSWORD_PQC_K1}"
            --ks-key-alias "${APP_KEY_ALIAS_PQC_K1}" --key-pass pass:"${APP_KEY_PASSWORD_PQC_K1}"
            --signer-lineage "${APP_KEY_LINEAGE_PQC_K1}" --hybrid-signer-role pqc
            --v4-signing-enabled false
            --out {}
            {.}.aligned.apk
    # Zip the signed APKs into a single APK set
    COMMAND ${CMAKE_COMMAND} -E remove -f "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_connected_device.apks"
    COMMAND ${CMAKE_COMMAND} -E chdir "${APP_INTERM_DIR}/apk_set/connected_device"
            zip -q -0 -r "${CMAKE_BINARY_DIR}/${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_connected_device.apks" . -x '*aligned.apk'
    DEPENDS "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}.aab"
    COMMENT "Creating connected device's APK set"
  )
else()
  add_custom_command(
    OUTPUT "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_connected_device.apks"
    COMMAND bundletool build-apks
            --bundle="${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}.aab"
            --output="${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_connected_device.apks"
            --ks "${APP_STORE_FILE_K0}" --ks-pass pass:"${APP_STORE_PASSWORD_K0}"
            --ks-key-alias "${APP_KEY_ALIAS_K0}" --key-pass pass:"${APP_KEY_PASSWORD_K0}"
            --connected-device
            --overwrite
    DEPENDS "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}.aab"
    COMMENT "Creating connected device's APK set"
  )
endif()
add_custom_target(create_apks_connected_device DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_connected_device.apks")

# Install the universal APK set on the connected device
add_custom_target(install_apks_universal
  COMMAND bundletool extract-apks
          --apks="${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_universal.apks"
          --output-dir="${APP_INTERM_DIR}/extracted_apks/universal"
          --device-spec="${APP_INTERM_DIR}/connected-device-spec.json"
  COMMAND fd
          . "${APP_INTERM_DIR}/extracted_apks/universal"
          -I -tf -e apk
          --exec-batch adb install-multiple
          -t -d
          --user ${DEVICE_USER}
  DEPENDS "${APP_OUTPUT_DIR}/${APP_OUTPUT_NAME}_universal.apks"
          "${APP_INTERM_DIR}/connected-device-spec.json"
  COMMENT "Installing universal APK set"
)

# Install the connected device's APK set
add_custom_target(install_apks_connected_device
  COMMAND bundletool extract-apks
          --apks="${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_connected_device.apks"
          --output-dir="${APP_INTERM_DIR}/extracted_apks/connected_device"
          --device-spec="${APP_INTERM_DIR}/connected-device-spec.json"
  COMMAND fd
          . "${APP_INTERM_DIR}/extracted_apks/connected_device"
          -I -tf -e apk
          --exec-batch adb install-multiple
          -t -d
          --user ${DEVICE_USER}
  DEPENDS "${APP_INTERM_DIR}/${APP_OUTPUT_NAME}_connected_device.apks"
          "${APP_INTERM_DIR}/connected-device-spec.json"
  COMMENT "Installing connected device's APK set"
)

# Uninstall the application from the connected device
add_custom_target(uninstall_app
  COMMAND adb uninstall ${APP_PACKAGE_NAME}
  COMMENT "Uninstalling the application"
)

# Clear the application's data on the connected device
add_custom_target(clear_app_data
  COMMAND adb shell pm clear --user ${DEVICE_USER} ${APP_PACKAGE_NAME}
  COMMENT "Clearing the application's data"
)

# Lint the project for code quality issues
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
  # For debug builds, allow hardcoding the debug mode in the manifest
  add_custom_command(
    OUTPUT "${APP_REPORT_DIR}/lint-results.html"
           "${APP_REPORT_DIR}/lint-results.sarif"
           "${APP_REPORT_DIR}/lint-results.txt"     
           "${APP_REPORT_DIR}/lint-results.xml"
    WORKING_DIRECTORY "${CMAKE_SOURCE_DIR}"
    COMMAND lint
            -Wall -Werror --exitcode
            --ignore HardcodedDebugMode
            --resources "app/src/main/res"
            --sources "app/src/main/c"
            "${CMAKE_BINARY_DIR}/${APP_INTERM_DIR}/AndroidManifest.xml"
            --html "${CMAKE_BINARY_DIR}/${APP_REPORT_DIR}/lint-results.html"
            --sarif "${CMAKE_BINARY_DIR}/${APP_REPORT_DIR}/lint-results.sarif"
            --text "${CMAKE_BINARY_DIR}/${APP_REPORT_DIR}/lint-results.txt"
            --xml "${CMAKE_BINARY_DIR}/${APP_REPORT_DIR}/lint-results.xml"
    DEPENDS "${APP_INTERM_DIR}/AndroidManifest.xml"
  )
else()
  add_custom_command(
    OUTPUT "${APP_REPORT_DIR}/lint-results.html"
           "${APP_REPORT_DIR}/lint-results.sarif"
           "${APP_REPORT_DIR}/lint-results.txt"
           "${APP_REPORT_DIR}/lint-results.xml"
    WORKING_DIRECTORY "${CMAKE_SOURCE_DIR}"
    COMMAND lint
            -Wall -Werror --exitcode
            --resources "app/src/main/res"
            --sources "app/src/main/c"
            "${CMAKE_BINARY_DIR}/${APP_INTERM_DIR}/AndroidManifest.xml"
            --html "${CMAKE_BINARY_DIR}/${APP_REPORT_DIR}/lint-results.html"
            --sarif "${CMAKE_BINARY_DIR}/${APP_REPORT_DIR}/lint-results.sarif"
            --text "${CMAKE_BINARY_DIR}/${APP_REPORT_DIR}/lint-results.txt"
            --xml "${CMAKE_BINARY_DIR}/${APP_REPORT_DIR}/lint-results.xml"
    DEPENDS "${APP_INTERM_DIR}/AndroidManifest.xml"
  )
endif()
add_custom_target(lint
  DEPENDS "${APP_REPORT_DIR}/lint-results.html"
          "${APP_REPORT_DIR}/lint-results.txt"
          "${APP_REPORT_DIR}/lint-results.xml"
  COMMENT "Linting the project"
)

# Display the ABIs supported by the connected device
add_custom_target(check_abis
  COMMAND ${CMAKE_COMMAND} -E echo "Primary ABI:"
  COMMAND adb shell getprop ro.product.cpu.abi
  COMMAND ${CMAKE_COMMAND} -E echo "Supported ABIs:"
  COMMAND adb shell getprop ro.product.cpu.abilist
  COMMENT "Querying device ABIs"
)

# Stream the application logs from the connected device
add_custom_target(logcat
  COMMAND adb logcat -c
  COMMAND adb logcat -v color -v brief raylib:V DEBUG:V AndroidRuntime:E *:S
  USES_TERMINAL
  COMMENT "Streaming application logs"
)

# Export the connected device specifications to a JSON file
add_custom_command(
  OUTPUT "${APP_INTERM_DIR}/connected-device-spec.json"
  COMMAND bundletool get-device-spec
          --output="${APP_INTERM_DIR}/connected-device-spec.json"
          --overwrite
  COMMENT "Exporting device spec"
)
add_custom_target(export_spec DEPENDS "${APP_INTERM_DIR}/connected-device-spec.json")

# Register untracked intermediate files for cleanup
set(APP_UNTRACKED_INTERM_FILES
  "${APP_COMPILED_RES_DIR}"
  "${APP_INTERM_DIR}/manifest"
  "${APP_INTERM_DIR}/apk_set"
  "${APP_INTERM_DIR}/extracted_apks"
)
set_property(DIRECTORY APPEND PROPERTY ADDITIONAL_CLEAN_FILES "${APP_UNTRACKED_INTERM_FILES}")
