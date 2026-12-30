cmake_minimum_required(VERSION 3.19)

option(RADPRO_SIMULATOR "Build the SDL-based simulator target" OFF)

# Firmware builds must use the ARM cross toolchain. Default to the bundled
# toolchain file so a plain "cmake -G Ninja -B <dir>" works.
if(NOT RADPRO_SIMULATOR AND NOT CMAKE_TOOLCHAIN_FILE)
    set(CMAKE_TOOLCHAIN_FILE "${CMAKE_CURRENT_SOURCE_DIR}/cmake/arm-none-eabi.cmake" CACHE FILEPATH "Toolchain file")
endif()

# Visual Studio generators always compile with MSVC (the toolchain file's
# compiler is ignored), which cannot build the firmware.
if(NOT RADPRO_SIMULATOR AND CMAKE_GENERATOR MATCHES "Visual Studio")
    message(FATAL_ERROR
        "The '${CMAKE_GENERATOR}' generator cannot build the ARM firmware (it always uses MSVC).\n"
        "Use Ninja instead, e.g.:\n"
        "  cmake --preset fnirsi-gc01_ch32f103r8\n"
        "  cmake -G Ninja -B build/<board>-<language> -DRADPRO_BOARD=<board> -DRADPRO_LANGUAGE=<language>\n"
        "or cmake-build.sh / cmake-build.bat. Delete the build directory first: the generator of an "
        "existing build directory cannot be changed.")
endif()

# Project setup
project(radpro LANGUAGES C ASM)

if(NOT RADPRO_SIMULATOR AND NOT (CMAKE_C_COMPILER_ID STREQUAL "GNU" AND CMAKE_SYSTEM_PROCESSOR STREQUAL "arm"))
    message(FATAL_ERROR
        "Firmware builds need arm-none-eabi-gcc, but the C compiler is "
        "'${CMAKE_C_COMPILER}' (${CMAKE_C_COMPILER_ID}, ${CMAKE_SYSTEM_PROCESSOR}).\n"
        "This usually means the build directory was configured without the toolchain file. "
        "Delete the build directory and configure again with "
        "-DCMAKE_TOOLCHAIN_FILE=cmake/arm-none-eabi.cmake (or use the presets).")
endif()

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)

# Build options
set(RADPRO_BOARD "fnirsi-gc01_ch32f103r8" CACHE STRING "Target board configuration for firmware builds")
set(RADPRO_LANGUAGE "en" CACHE STRING "Language for strings and font selection")

# Directory paths
set(RADPRO_SOURCE_DIR "${CMAKE_SOURCE_DIR}/platform.io")
set(RADPRO_BOARD_DIR "${RADPRO_SOURCE_DIR}/boards")
set(RADPRO_SCRIPT_DIR "${RADPRO_SOURCE_DIR}/scripts")

# Supported board configurations
set(RADPRO_SUPPORTED_BOARDS
    fnirsi-gc01_ch32f103r8
    fnirsi-gc01_apm32f103rb
    fnirsi-gc03
    fs2011-stm32f051c8
    fs2011-gd32f150c8
    fs2011-gd32f103c8
    bosean-fs600
    bosean-fs1000
    bosean-fs5000
    bosean-fs5000_landscape
    gq-gmc800
    gq-gmc800_landscape
)

# Supported loaders (programs that run from RAM to update the firmware)
set(RADPRO_SUPPORTED_LOADERS
    loader-fnirsi-gc01_ch32f103r8
    loader-fnirsi-gc01_apm32f103rb
    loader-fnirsi-gc03
    loader-fs2011-stm32f051c8
    loader-fs2011-gd32f150c8
    loader-fs2011-gd32f103c8
    loader-bosean-fs600
    loader-bosean-fs1000
    loader-gq-gmc800v2
)

# Validate board selection
set(RADPRO_LOADER FALSE)
if(NOT RADPRO_SIMULATOR)
    if(RADPRO_BOARD IN_LIST RADPRO_SUPPORTED_LOADERS)
        set(RADPRO_LOADER TRUE)
    elseif(NOT RADPRO_BOARD IN_LIST RADPRO_SUPPORTED_BOARDS)
        message(FATAL_ERROR "Unsupported RADPRO_BOARD: ${RADPRO_BOARD}\nSupported values: ${RADPRO_SUPPORTED_BOARDS};${RADPRO_SUPPORTED_LOADERS}")
    endif()
endif()

# Validate language selection
if(NOT EXISTS "${RADPRO_SOURCE_DIR}/src/system/strings/${RADPRO_LANGUAGE}.h")
    message(FATAL_ERROR "Unsupported RADPRO_LANGUAGE: ${RADPRO_LANGUAGE} (no strings file found)")
endif()

# Firmware build directories are expected to be named <board>-<language>
# (e.g. build/fnirsi-gc01_ch32f103r8-en), which is what tools/sign.py looks for.
# Loader build directories are named <loader>, for tools/test-bootloader.py.
if(RADPRO_LOADER)
    get_filename_component(_radpro_binary_dir_name "${CMAKE_BINARY_DIR}" NAME)
    if(NOT _radpro_binary_dir_name STREQUAL RADPRO_BOARD)
        message(WARNING
            "Build directory '${_radpro_binary_dir_name}' does not match the expected name "
            "'${RADPRO_BOARD}'. tools/test-bootloader.py looks for <build folder>/${RADPRO_BOARD}/.")
    endif()
elseif(NOT RADPRO_SIMULATOR)
    set(RADPRO_BUILD_NAME "${RADPRO_BOARD}-${RADPRO_LANGUAGE}")
    get_filename_component(_radpro_binary_dir_name "${CMAKE_BINARY_DIR}" NAME)
    if(NOT _radpro_binary_dir_name STREQUAL RADPRO_BUILD_NAME)
        message(WARNING
            "Build directory '${_radpro_binary_dir_name}' does not match the expected name "
            "'${RADPRO_BUILD_NAME}'. tools/sign.py looks for build/${RADPRO_BUILD_NAME}/.")
    endif()
endif()

# ============================================================================
# Helper Functions
# ============================================================================

# Map board name to JSON file name
function(radpro_board_json board out_json)
    # Loaders use the MCU of their device
    string(REGEX REPLACE "^loader-" "" board "${board}")
    if(board STREQUAL "fnirsi-gc01_ch32f103r8")
        set(${out_json} "ch32f103r8" PARENT_SCOPE)
    elseif(board STREQUAL "fnirsi-gc01_apm32f103rb")
        set(${out_json} "apm32f103rb" PARENT_SCOPE)
    elseif(board STREQUAL "fnirsi-gc03")
        set(${out_json} "ch32f203rc" PARENT_SCOPE)
    elseif(board STREQUAL "fs2011-stm32f051c8")
        set(${out_json} "stm32f051c8" PARENT_SCOPE)
    elseif(board STREQUAL "fs2011-gd32f150c8")
        set(${out_json} "gd32f150c8" PARENT_SCOPE)
    elseif(board STREQUAL "fs2011-gd32f103c8")
        set(${out_json} "gd32f103c8" PARENT_SCOPE)
    elseif(board STREQUAL "bosean-fs600" OR board STREQUAL "bosean-fs1000")
        set(${out_json} "stm32g070cb" PARENT_SCOPE)
    elseif(board STREQUAL "bosean-fs5000" OR board STREQUAL "bosean-fs5000_landscape")
        set(${out_json} "stm32l431rc" PARENT_SCOPE)
    elseif(board STREQUAL "gq-gmc800" OR board STREQUAL "gq-gmc800_landscape" OR board STREQUAL "gq-gmc800v2")
        set(${out_json} "gd32f303rc" PARENT_SCOPE)
    else()
        message(FATAL_ERROR "No board JSON mapping for ${board}")
    endif()
endfunction()

# Extract value from JSON string (handles nested objects)
function(radpro_json_extract json key output)
    # Match the key anywhere in the JSON, capturing the value in quotes
    # Use .* to allow matching across newlines in CMake regex
    string(REGEX MATCH "\"${key}\"[ \t\r\n]*:[ \t\r\n]*\"([^\"]*)\"" _ "${json}")
    set(${output} "${CMAKE_MATCH_1}" PARENT_SCOPE)
endfunction()

# ============================================================================
# SDL Simulator Build
# ============================================================================

if(RADPRO_SIMULATOR)
    # Mirrors the upstream simulator build: the full application sources
    # (minus the STM32 hardware layer) plus the SDL peripheral emulation,
    # built once per display variant.
    file(GLOB_RECURSE RADPRO_SIM_SOURCES CONFIGURE_DEPENDS
        "${RADPRO_SOURCE_DIR}/src/*.c"
        "${RADPRO_SOURCE_DIR}/lib/mcu-renderer/*.c"
        "${RADPRO_SOURCE_DIR}/lib/mcu-max/*.c"
    )
    list(FILTER RADPRO_SIM_SOURCES EXCLUDE REGEX ".*/src/stm32/.*")

    # Simulated device configuration (shared by all variants)
    set(RADPRO_SIM_DEFINES
        SIMULATOR
        LANGUAGE="${RADPRO_LANGUAGE}"
        STRINGS="system/strings/${RADPRO_LANGUAGE}.h"
        MCUMAX_PAWN_EVAL_DISABLED

        FLASH_BASE_=0x0
        FLASH_SIZE_=0x10000
        FLASH_PAGE_SIZE=0x400
        FLASH_WORD_SIZE=0x2
        FIRMWARE_BASE=0
        FIRMWARE_SIZE=0

        START_POWERED
        TUBE_HV_PWM
        SIMULATE_PULSES
        KEYBOARD_5_KEYS
        KEYBOARD_KEY_POWER_OK
        MCURENDERER_SDL
        BUZZER
        VIBRATOR
        PULSE_LED
        APP_CLOUDCHAMBER
        APP_INTERVALS
        APP_RNG
        APP_CHESS
    )
    set(RADPRO_SIM_INCLUDE_DIRS
        "${RADPRO_SOURCE_DIR}/src"
        "${RADPRO_SOURCE_DIR}/lib/mcu-renderer"
        "${RADPRO_SOURCE_DIR}/lib/mcu-max"
    )
    set(RADPRO_SIM_LIBRARIES "")

    if(EMSCRIPTEN)
        set(RADPRO_SIM_COMPILE_OPTIONS -O3 -sUSE_SDL=2)
        set(RADPRO_SIM_LINK_OPTIONS -sUSE_SDL=2)
        list(APPEND RADPRO_SIM_LIBRARIES SDL2)
    else()
        list(APPEND RADPRO_SIM_DEFINES _CRT_SECURE_NO_WARNINGS)
        set(RADPRO_SIM_COMPILE_OPTIONS $<$<NOT:$<C_COMPILER_ID:MSVC>>:-O3>)
        if(MSVC)
            set(RADPRO_SIM_LINK_OPTIONS /NODEFAULTLIB:libcmt /NODEFAULTLIB:libcmtd)
        else()
            set(RADPRO_SIM_LINK_OPTIONS "")
        endif()

        # SDL2main is deliberately not linked: main.c defines a plain main()
        # without including SDL.h, so there is no SDL_main for it to call
        # (with MinGW, linking it fails with "undefined reference to SDL_main").
        find_package(SDL2 CONFIG REQUIRED)
        list(APPEND RADPRO_SIM_LIBRARIES
            $<IF:$<TARGET_EXISTS:SDL2::SDL2>,SDL2::SDL2,SDL2::SDL2-static>
        )

        # Serial port emulation is optional: it needs the sercomm library
        # (provided by vcpkg upstream).
        find_path(SERCOMM_INCLUDE_DIR sercomm/sercomm.h)
        find_library(SERCOMM_LIB NAMES sercomm)
        if(SERCOMM_INCLUDE_DIR AND SERCOMM_LIB)
            list(APPEND RADPRO_SIM_DEFINES SIMULATOR_COMM)
            list(APPEND RADPRO_SIM_INCLUDE_DIRS "${SERCOMM_INCLUDE_DIR}")
            list(APPEND RADPRO_SIM_LIBRARIES "${SERCOMM_LIB}")
        else()
            message(STATUS "sercomm not found: building the simulator without serial port support")
        endif()
    endif()

    set(_font_dir "ui/fonts")
    set(_lang "${RADPRO_LANGUAGE}")

    # radpro_add_simulator(<target> <display/font definitions>...)
    function(radpro_add_simulator target)
        add_executable(${target} ${RADPRO_SIM_SOURCES})
        set_target_properties(${target} PROPERTIES
            C_STANDARD 23
            C_STANDARD_REQUIRED ON
        )
        target_include_directories(${target} PRIVATE ${RADPRO_SIM_INCLUDE_DIRS})
        target_compile_definitions(${target} PRIVATE ${RADPRO_SIM_DEFINES} ${ARGN})
        target_compile_options(${target} PRIVATE ${RADPRO_SIM_COMPILE_OPTIONS})
        target_link_options(${target} PRIVATE ${RADPRO_SIM_LINK_OPTIONS})
        target_link_libraries(${target} PRIVATE ${RADPRO_SIM_LIBRARIES})
    endfunction()

    radpro_add_simulator(radpro-monochrome
        DISPLAY_128X64
        DISPLAY_MONOCHROME
        FONT_SYMBOLS="${_font_dir}/font_symbols_monochrome.h"
        FONT_LARGE="${_font_dir}/font_large_monochrome.h"
        FONT_SMALL="${_font_dir}/font_small_${_lang}_monochrome.h"
        FONT_MEDIUM="${_font_dir}/font_medium_${_lang}_monochrome.h"
    )

    radpro_add_simulator(radpro-color-landscape
        DISPLAY_320X240
        DISPLAY_COLOR
        FONT_SYMBOLS="${_font_dir}/font_symbols_color.h"
        FONT_LARGE="${_font_dir}/font_large_color_115.h"
        FONT_SMALL="${_font_dir}/font_small_${_lang}_color_21.h"
        FONT_MEDIUM="${_font_dir}/font_medium_${_lang}_color_32.h"
    )

    radpro_add_simulator(radpro-color-portrait
        DISPLAY_240X320
        DISPLAY_COLOR
        FONT_SYMBOLS="${_font_dir}/font_symbols_color.h"
        FONT_LARGE="${_font_dir}/font_large_color_84.h"
        FONT_SMALL="${_font_dir}/font_small_${_lang}_color_21.h"
        FONT_MEDIUM="${_font_dir}/font_medium_${_lang}_color_32.h"
    )

    radpro_add_simulator(radpro-color-portrait-125ppi
        DISPLAY_240X320
        DISPLAY_125PPI
        DISPLAY_COLOR
        FONT_SYMBOLS="${_font_dir}/font_symbols_color.h"
        FONT_LARGE="${_font_dir}/font_large_color_84.h"
        FONT_SMALL="${_font_dir}/font_small_${_lang}_color_16.h"
        FONT_MEDIUM="${_font_dir}/font_medium_${_lang}_color_24.h"
    )

    return()
endif()

# ============================================================================
# Firmware Build
# ============================================================================

# Read board configuration from JSON
radpro_board_json(${RADPRO_BOARD} RADPRO_BOARD_JSON)
set(RADPRO_BOARD_JSON_PATH "${RADPRO_BOARD_DIR}/${RADPRO_BOARD_JSON}.json")

if(NOT EXISTS "${RADPRO_BOARD_JSON_PATH}")
    message(FATAL_ERROR "Board configuration file not found: ${RADPRO_BOARD_JSON_PATH}")
endif()

file(READ "${RADPRO_BOARD_JSON_PATH}" RADPRO_BOARD_JSON_CONTENT)
radpro_json_extract("${RADPRO_BOARD_JSON_CONTENT}" cpu RADPRO_BOARD_CPU)
radpro_json_extract("${RADPRO_BOARD_JSON_CONTENT}" extra_flags RADPRO_BOARD_EXTRA_FLAGS)
radpro_json_extract("${RADPRO_BOARD_JSON_CONTENT}" f_cpu RADPRO_BOARD_F_CPU)
radpro_json_extract("${RADPRO_BOARD_JSON_CONTENT}" product_line RADPRO_BOARD_PRODUCT_LINE)

# Process extra flags from board JSON and extract defines
# The extra_flags string has format like: "-D STM32 -D STM32F1 -D FLASH_BASE_=0x08000000"
set(RADPRO_BOARD_JSON_DEFINES "")
if(RADPRO_BOARD_EXTRA_FLAGS)
    # Replace "-D " with "-D" to normalize
    string(REGEX REPLACE "-D " "-D" _normalized_flags "${RADPRO_BOARD_EXTRA_FLAGS}")
    # Split by spaces into a list
    string(REGEX REPLACE " +" ";" _flag_list "${_normalized_flags}")

    # Extract defines from each flag
    foreach(_flag ${_flag_list})
        if(_flag MATCHES "^-D(.+)")
            list(APPEND RADPRO_BOARD_JSON_DEFINES "${CMAKE_MATCH_1}")
        endif()
    endforeach()
endif()

# ============================================================================
# Loader Build
# ============================================================================

# The loaders are programs that run from RAM to update the firmware (see
# "Loaders" in docs/developers-manual.md). They are not flashed or signed, and
# do not depend on the language. Matches the [env:loader-*] sections of
# platformio.ini.
if(RADPRO_LOADER)
    set(RADPRO_LOADER_DEFINES LOADER ${RADPRO_BOARD_JSON_DEFINES})
    if(RADPRO_BOARD_F_CPU)
        list(APPEND RADPRO_LOADER_DEFINES F_CPU=${RADPRO_BOARD_F_CPU})
    endif()

    # Start of the loader in RAM, for devices with USB: BOOTLOADER_PROGRAM_BASE
    # in the header file of the device
    set(RADPRO_LOADER_BASE "")

    if(RADPRO_BOARD MATCHES "^loader-fs2011-")
        list(APPEND RADPRO_LOADER_DEFINES FS2011 PWR_USB_USART FIRMWARE_BASE=0x08000000)
    elseif(RADPRO_BOARD STREQUAL "loader-bosean-fs600")
        list(APPEND RADPRO_LOADER_DEFINES FS600 FIRMWARE_BASE=0x08000000)
    elseif(RADPRO_BOARD STREQUAL "loader-bosean-fs1000")
        list(APPEND RADPRO_LOADER_DEFINES FS1000 FIRMWARE_BASE=0x08000000)
    elseif(RADPRO_BOARD MATCHES "^loader-fnirsi-gc01_")
        list(APPEND RADPRO_LOADER_DEFINES GC01 FIRMWARE_BASE=0x08004000)
        set(RADPRO_LOADER_BASE 0x20003400)
    elseif(RADPRO_BOARD STREQUAL "loader-fnirsi-gc03")
        list(APPEND RADPRO_LOADER_DEFINES GC03 FIRMWARE_BASE=0x08006000)
        set(RADPRO_LOADER_BASE 0x20005400)
    elseif(RADPRO_BOARD STREQUAL "loader-gq-gmc800v2")
        list(APPEND RADPRO_LOADER_DEFINES GMC800 GMC800V2 FIRMWARE_BASE=0x08005000 STM32_SYNC_PERIPHERALS)
        set(RADPRO_LOADER_BASE 0x20004000)
    else()
        message(FATAL_ERROR "No loader configuration for ${RADPRO_BOARD}")
    endif()

    set(RADPRO_LOADER_SOURCES
        "${RADPRO_SOURCE_DIR}/src/stm32/stm32_loader.c"
        "${RADPRO_SOURCE_DIR}/src/stm32/stm32_flash.c"
    )
    set(RADPRO_LOADER_LINK_OPTIONS "")
    if(RADPRO_LOADER_BASE)
        list(APPEND RADPRO_LOADER_DEFINES USBD_ASM_DRIVER USB_PMASIZE=0x200)
        file(GLOB _usb_sources CONFIGURE_DEPENDS
            "${RADPRO_SOURCE_DIR}/lib/libusb_stm32/*.c"
            "${RADPRO_SOURCE_DIR}/lib/libusb_stm32/*.[sS]"
        )
        list(APPEND RADPRO_LOADER_SOURCES
            "${RADPRO_SOURCE_DIR}/src/stm32/stm32_usb.c"
            ${_usb_sources}
        )
        list(APPEND RADPRO_LOADER_LINK_OPTIONS "-Wl,--defsym=LOADER_BASE=${RADPRO_LOADER_BASE}")
        set(RADPRO_LOADER_LINKER_SCRIPT "${RADPRO_SCRIPT_DIR}/loader-usb.ld")
    else()
        set(RADPRO_LOADER_LINKER_SCRIPT "${RADPRO_SCRIPT_DIR}/loader.ld")
    endif()

    # Vendored CMSIS headers of the MCU family, e.g. STM32F1 -> stm32f1
    if(NOT RADPRO_BOARD_EXTRA_FLAGS MATCHES "STM32[FGL][0-9]")
        message(FATAL_ERROR "Unknown STM32 family in ${RADPRO_BOARD_JSON_PATH}")
    endif()
    string(TOLOWER "${CMAKE_MATCH_0}" _cmsis_family)
    set(_cmsis_core_dir "${CMAKE_SOURCE_DIR}/vendor/cmsis/core/Include")
    set(_cmsis_device_dir "${CMAKE_SOURCE_DIR}/vendor/cmsis/${_cmsis_family}/Include")
    foreach(_dir IN ITEMS "${_cmsis_core_dir}" "${_cmsis_device_dir}")
        if(NOT EXISTS "${_dir}")
            message(FATAL_ERROR
                "Vendored CMSIS headers not found at: ${_dir}\n"
                "Please run 'tools/vendor-cmsis.sh' or follow instructions in VENDOR_CMSIS_INSTRUCTIONS.md")
        endif()
    endforeach()

    set(RADPRO_LOADER_CPU_OPTIONS "-mcpu=${RADPRO_BOARD_CPU}" -mthumb -mfloat-abi=soft)

    add_executable(radpro-loader ${RADPRO_LOADER_SOURCES})
    target_include_directories(radpro-loader PRIVATE
        "${RADPRO_SOURCE_DIR}/src"
        "${RADPRO_SOURCE_DIR}/lib/stm32"
        "${RADPRO_SOURCE_DIR}/lib/libusb_stm32"
        "${_cmsis_core_dir}"
        "${_cmsis_device_dir}"
    )
    target_compile_definitions(radpro-loader PRIVATE ${RADPRO_LOADER_DEFINES})
    target_compile_options(radpro-loader PRIVATE
        -Os
        -flto
        -ffunction-sections
        -fdata-sections
        -Wall
        ${RADPRO_LOADER_CPU_OPTIONS}
    )
    target_link_options(radpro-loader PRIVATE
        -nostdlib
        -flto
        -Os
        # The linker fails if link-time optimization is the first to need the C library
        -Wl,-u,memset
        -Wl,--gc-sections
        "-Wl,-Map=${CMAKE_BINARY_DIR}/firmware.map"
        # Size-optimized C library, like PlatformIO
        --specs=nano.specs
        ${RADPRO_LOADER_CPU_OPTIONS}
        ${RADPRO_LOADER_LINK_OPTIONS}
        "-T${RADPRO_LOADER_LINKER_SCRIPT}"
    )
    target_link_libraries(radpro-loader PRIVATE -lc -lgcc)

    # Same file names as PlatformIO, so that "test-bootloader.py -b ../build"
    # finds build/<loader>/firmware.bin
    set_target_properties(radpro-loader PROPERTIES
        OUTPUT_NAME firmware
        SUFFIX ".elf"
        LINK_DEPENDS "${RADPRO_LOADER_LINKER_SCRIPT}"
    )
    add_custom_command(TARGET radpro-loader POST_BUILD
        COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:radpro-loader> "${CMAKE_BINARY_DIR}/firmware.bin"
        BYPRODUCTS "${CMAKE_BINARY_DIR}/firmware.bin"
        COMMENT "Generating firmware.bin (loader, runs from RAM: do not flash)"
        VERBATIM
    )

    message(STATUS "Loader:        ${RADPRO_BOARD}")
    message(STATUS "CPU:           ${RADPRO_BOARD_CPU}")
    message(STATUS "Linker script: ${RADPRO_LOADER_LINKER_SCRIPT}")

    return()
endif()

# Base build flags (from platformio.ini [base] section)
set(RADPRO_BOARD_DEFINES
    QFP
    MCURENDERER_WITHOUT_BITMAP_SUPPORT
    MCUMAX_PAWN_EVAL_DISABLED
    ${RADPRO_BOARD_JSON_DEFINES}
)

set(RADPRO_BOARD_LINK_OPTIONS
    "-Wl,--undefined=main"
    "-Wl,--undefined=SystemInit"
    "-Wl,--undefined=_init"
    "-Wl,--defsym,__aeabi_fadd=qfp_fadd"
    "-Wl,--defsym,__aeabi_fsub=qfp_fsub"
    "-Wl,--defsym,__aeabi_fmul=qfp_fmul"
    "-Wl,--defsym,__aeabi_fdiv=qfp_fdiv"
    "-Wl,--defsym,__aeabi_f2iz=qfp_float2int"
    "-Wl,--defsym,__aeabi_f2uiz=qfp_float2uint"
    "-Wl,--defsym,__aeabi_i2f=qfp_int2float"
    "-Wl,--defsym,__aeabi_ui2f=qfp_uint2float"
    "-Wl,--defsym,__aeabi_fcmpeq=cmath_fcmpeq"
    "-Wl,--defsym,__aeabi_fcmplt=cmath_fcmplt"
    "-Wl,--defsym,__aeabi_fcmple=cmath_fcmple"
    "-Wl,--defsym,__aeabi_fcmpge=cmath_fcmpge"
    "-Wl,--defsym,__aeabi_fcmpgt=cmath_fcmpgt"
    "-Wl,--defsym,__aeabi_fcmpun=cmath_fcmpun"
    "-Wl,--defsym,logf=qfp_fln"
    "-Wl,--defsym,expf=qfp_fexp"
    "-Wl,--defsym,sqrtf=qfp_fsqrt"
)

# Board-specific configuration
set(RADPRO_BOARD_LINKER_SCRIPT "")
set(RADPRO_INCLUDE_USB FALSE)

if(RADPRO_BOARD STREQUAL "fnirsi-gc01_ch32f103r8")
    list(APPEND RADPRO_BOARD_DEFINES
        GC01
        FIRMWARE_BASE=0x08004000
        FIRMWARE_SIZE=0xb800
        BOOTLOADER
        BOOTLOADER_RAM
        START_POWERED
        USBD_ASM_DRIVER
        USB_PMASIZE=0x200
        TUBE_HV_PWM
        KEYBOARD_5_KEYS
        KEYBOARD_KEY_POWER_OK
        DISPLAY_320X240
        DISPLAY_COLOR
        MCURENDERER_GLYPH_WIDTH_MAX=64
        BUZZER
        VIBRATOR
        PULSE_LED
        DISPLAY_EXTRA_COLOR_SCHEMES
        APP_CLOUDCHAMBER
        APP_INTERVALS
    )
    set(RADPRO_INCLUDE_USB TRUE)
    set(RADPRO_BOARD_LINKER_SCRIPT "${RADPRO_SCRIPT_DIR}/gc01.ld")
elseif(RADPRO_BOARD STREQUAL "fnirsi-gc01_apm32f103rb")
    list(APPEND RADPRO_BOARD_DEFINES
        GC01
        FIRMWARE_BASE=0x08004000
        FIRMWARE_SIZE=0xe000
        BOOTLOADER
        BOOTLOADER_RAM
        START_POWERED
        USBD_ASM_DRIVER
        USB_PMASIZE=0x200
        TUBE_HV_PWM
        KEYBOARD_5_KEYS
        KEYBOARD_KEY_POWER_OK
        DISPLAY_320X240
        DISPLAY_COLOR
        MCURENDERER_GLYPH_WIDTH_MAX=64
        BUZZER
        VIBRATOR
        PULSE_LED
        TUBE_DEFAULT_HVPROFILE_IN_FLASH
        APP_CLOUDCHAMBER
        APP_INTERVALS
        APP_RNG
        APP_CHESS
    )
    set(RADPRO_INCLUDE_USB TRUE)
    set(RADPRO_BOARD_LINKER_SCRIPT "${RADPRO_SCRIPT_DIR}/gc01.ld")
elseif(RADPRO_BOARD STREQUAL "fnirsi-gc03")
    list(APPEND RADPRO_BOARD_DEFINES
        GC03
        FIRMWARE_BASE=0x08006000
        FIRMWARE_SIZE=0xe000
        BOOTLOADER
        BOOTLOADER_RAM
        USB_AUTOPOWER_ON
        USBD_ASM_DRIVER
        USB_PMASIZE=0x200
        TUBE_HV_PWM
        TUBE_DEFAULT_HVPROFILE_IN_FLASH
        EMFMETER
        KEYBOARD_5_KEYS
        KEYBOARD_KNOB
        DISPLAY_240X320
        DISPLAY_COLOR
        MCURENDERER_GLYPH_WIDTH_MAX=64
        BUZZER
        VIBRATOR
        PULSE_LED
        ALERT_LED
        LED_MULTIPLEX
        APP_CLOUDCHAMBER
        APP_INTERVALS
        APP_RNG
        APP_CHESS
    )
    set(RADPRO_INCLUDE_USB TRUE)
    set(RADPRO_BOARD_LINKER_SCRIPT "${RADPRO_SCRIPT_DIR}/gc03.ld")
elseif(RADPRO_BOARD STREQUAL "fs2011-stm32f051c8" OR RADPRO_BOARD STREQUAL "fs2011-gd32f150c8" OR RADPRO_BOARD STREQUAL "fs2011-gd32f103c8")
    list(APPEND RADPRO_BOARD_DEFINES
        FS2011
        FIRMWARE_BASE=0x08000000
        FIRMWARE_SIZE=0xa800
        BOOTLOADER
        BOOTLOADER_RAM
        PWR_USB_USART
        FAST_SYSTEM_CLOCK
        BATTERY_REMOVABLE
        TUBE_HV_PWM
        KEYBOARD_5_KEYS
        DISPLAY_128X64
        DISPLAY_MONOCHROME
        MCURENDERER_GLYPH_WIDTH_MAX=32
        BUZZER
        VIBRATOR
        APP_CLOUDCHAMBER
        APP_INTERVALS
        APP_RNG
        APP_CHESS
    )
elseif(RADPRO_BOARD STREQUAL "bosean-fs600")
    list(APPEND RADPRO_BOARD_DEFINES
        FS600
        FIRMWARE_BASE=0x08000000
        FIRMWARE_SIZE=0xa800
        BOOTLOADER
        BOOTLOADER_RAM
        FAST_SYSTEM_CLOCK
        BATTERY_REMOVABLE
        PWR_USB
        TUBE_HV_PWM
        KEYBOARD_5_KEYS
        KEYBOARD_KEY_POWER_OK
        DISPLAY_128X64
        DISPLAY_MONOCHROME
        MCURENDERER_GLYPH_WIDTH_MAX=32
        BUZZER
        PULSE_LED
        APP_CLOUDCHAMBER
        APP_INTERVALS
        APP_RNG
        APP_CHESS
    )
elseif(RADPRO_BOARD STREQUAL "bosean-fs1000")
    list(APPEND RADPRO_BOARD_DEFINES
        FS1000
        FIRMWARE_BASE=0x08000000
        FIRMWARE_SIZE=0xa800
        BOOTLOADER
        BOOTLOADER_RAM
        FAST_SYSTEM_CLOCK
        BATTERY_REMOVABLE
        PWR_USB
        TUBE_HV_PWM
        KEYBOARD_2_KEYS
        DISPLAY_128X64
        DISPLAY_MONOCHROME
        MCURENDERER_GLYPH_WIDTH_MAX=32
        BUZZER
        PULSE_LED
        APP_CLOUDCHAMBER
        APP_INTERVALS
        APP_RNG
        APP_CHESS
    )
elseif(RADPRO_BOARD STREQUAL "bosean-fs5000")
    list(APPEND RADPRO_BOARD_DEFINES
        FS5000
        FIRMWARE_BASE=0x08000000
        FIRMWARE_SIZE=0xd000
        USB_AUTOPOWER_ON
        BOOTLOADER
        STM32_SYNC_PERIPHERALS
        PWR_VCC
        PWR_USB
        KEYBOARD_3_KEYS
        DISPLAY_COLOR
        MCURENDERER_GLYPH_WIDTH_MAX=64
        BUZZER
        VIBRATOR
        PULSE_LED
        ALERT_LED
        APP_CLOUDCHAMBER
        APP_INTERVALS
        APP_RNG
        APP_CHESS
        DISPLAY_240X320
    )
elseif(RADPRO_BOARD STREQUAL "bosean-fs5000_landscape")
    list(APPEND RADPRO_BOARD_DEFINES
        FS5000
        FIRMWARE_BASE=0x08000000
        FIRMWARE_SIZE=0xd000
        USB_AUTOPOWER_ON
        BOOTLOADER
        STM32_SYNC_PERIPHERALS
        PWR_VCC
        PWR_USB
        KEYBOARD_3_KEYS
        DISPLAY_COLOR
        MCURENDERER_GLYPH_WIDTH_MAX=64
        BUZZER
        VIBRATOR
        PULSE_LED
        ALERT_LED
        APP_CLOUDCHAMBER
        APP_INTERVALS
        APP_RNG
        APP_CHESS
        DISPLAY_320X240
    )
elseif(RADPRO_BOARD STREQUAL "gq-gmc800")
    list(APPEND RADPRO_BOARD_DEFINES
        GMC800
        FIRMWARE_BASE=0x08000000
        FIRMWARE_SIZE=0xd000
        BOOTLOADER
        USB_AUTOPOWER_ON
        STM32_SYNC_PERIPHERALS
        PWR_USB
        TUBE_HV_PWM
        KEYBOARD_4_KEYS
        DISPLAY_COLOR
        MCURENDERER_GLYPH_WIDTH_MAX=64
        DISPLAY_125PPI
        PULSE_LED_EN
        ALERT_LED_EN
        PULSESOUND_ENABLE
        VOICE
        VIBRATOR
        APP_CLOUDCHAMBER
        APP_INTERVALS
        APP_RNG
        APP_CHESS
        DISPLAY_240X320
    )
elseif(RADPRO_BOARD STREQUAL "gq-gmc800_landscape")
    list(APPEND RADPRO_BOARD_DEFINES
        GMC800
        FIRMWARE_BASE=0x08000000
        FIRMWARE_SIZE=0xd000
        BOOTLOADER
        USB_AUTOPOWER_ON
        STM32_SYNC_PERIPHERALS
        PWR_USB
        TUBE_HV_PWM
        KEYBOARD_4_KEYS
        DISPLAY_COLOR
        MCURENDERER_GLYPH_WIDTH_MAX=64
        DISPLAY_125PPI
        PULSE_LED_EN
        ALERT_LED_EN
        PULSESOUND_ENABLE
        VOICE
        VIBRATOR
        APP_CLOUDCHAMBER
        APP_INTERVALS
        APP_RNG
        APP_CHESS
        DISPLAY_320X240
    )
endif()

# The remaining boards run from the start of flash and use the stock ST linker
# script for their MCU (the one PlatformIO selects automatically).
if(NOT RADPRO_BOARD_LINKER_SCRIPT)
    if(RADPRO_BOARD STREQUAL "fs2011-stm32f051c8" OR RADPRO_BOARD STREQUAL "fs2011-gd32f150c8")
        set(RADPRO_BOARD_LINKER_SCRIPT "${RADPRO_SCRIPT_DIR}/stm32f051c8.ld")
    elseif(RADPRO_BOARD STREQUAL "fs2011-gd32f103c8")
        set(RADPRO_BOARD_LINKER_SCRIPT "${RADPRO_SCRIPT_DIR}/stm32f103c8.ld")
    elseif(RADPRO_BOARD MATCHES "^bosean-fs(600|1000)$")
        set(RADPRO_BOARD_LINKER_SCRIPT "${RADPRO_SCRIPT_DIR}/stm32g070cb.ld")
    elseif(RADPRO_BOARD MATCHES "^bosean-fs5000")
        set(RADPRO_BOARD_LINKER_SCRIPT "${RADPRO_SCRIPT_DIR}/stm32l431rc.ld")
    elseif(RADPRO_BOARD MATCHES "^gq-gmc800")
        set(RADPRO_BOARD_LINKER_SCRIPT "${RADPRO_SCRIPT_DIR}/stm32f103rc.ld")
    else()
        message(FATAL_ERROR "No linker script configured for board ${RADPRO_BOARD}")
    endif()
endif()

# Flash address of the firmware, shown in the build summary
set(RADPRO_FIRMWARE_BASE "")
foreach(_define IN LISTS RADPRO_BOARD_DEFINES)
    if(_define MATCHES "^FIRMWARE_BASE=(.+)$")
        set(RADPRO_FIRMWARE_BASE "${CMAKE_MATCH_1}")
    endif()
endforeach()
if(NOT RADPRO_FIRMWARE_BASE)
    message(FATAL_ERROR "No FIRMWARE_BASE defined for board ${RADPRO_BOARD}")
endif()

# Set up CPU-specific compile options
set(RADPRO_BOARD_COMPILE_OPTIONS "")
if(RADPRO_BOARD_CPU)
    list(APPEND RADPRO_BOARD_COMPILE_OPTIONS
        "-mcpu=${RADPRO_BOARD_CPU}"
        "-mthumb"
        "-mfloat-abi=soft"
    )
endif()

# Add F_CPU definition
if(RADPRO_BOARD_F_CPU)
    list(APPEND RADPRO_BOARD_DEFINES F_CPU=${RADPRO_BOARD_F_CPU})
endif()

# ============================================================================
# Language, Font and Firmware Size Configuration
# ============================================================================

# FIRMWARE_SIZE in the board blocks above is only a fallback; the actual value
# depends on the language and comes from platformio.ini (see below).
set(RADPRO_FALLBACK_FIRMWARE_SIZE "")
foreach(_define IN LISTS RADPRO_BOARD_DEFINES)
    if(_define MATCHES "^FIRMWARE_SIZE=(.+)$")
        set(RADPRO_FALLBACK_FIRMWARE_SIZE "${CMAKE_MATCH_1}")
    endif()
endforeach()
list(FILTER RADPRO_BOARD_DEFINES EXCLUDE REGEX "^FIRMWARE_SIZE=")

# platformio.ini is the single source of truth for the per-language settings:
# each [env:<board>-<language>] section defines FIRMWARE_SIZE, LANGUAGE, STRINGS
# and the FONT_* headers. Use the same values so both build systems match.
set(RADPRO_LANGUAGE_KEYS FIRMWARE_SIZE LANGUAGE STRINGS FONT_SMALL FONT_MEDIUM FONT_LARGE FONT_SYMBOLS)
set(RADPRO_PLATFORMIO_INI "${RADPRO_SOURCE_DIR}/platformio.ini")
set(RADPRO_PIO_ENV "${RADPRO_BOARD}-${RADPRO_LANGUAGE}")
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${RADPRO_PLATFORMIO_INI}")

set(_pio_env_section "")
if(EXISTS "${RADPRO_PLATFORMIO_INI}")
    file(READ "${RADPRO_PLATFORMIO_INI}" _pio_ini)
    # Section body: everything after the header up to the next "[" (no section uses "[" in its body)
    string(REGEX MATCH "\\[env:${RADPRO_PIO_ENV}\\][^[]*" _pio_env_section "${_pio_ini}")
endif()

set(RADPRO_LANGUAGE_DEFINITIONS "")
if(_pio_env_section)
    foreach(_key IN LISTS RADPRO_LANGUAGE_KEYS)
        # Matches e.g.  -DFONT_SMALL='"fonts/font_small_en_color_21.h"'  or  -DFIRMWARE_SIZE=0xb800
        if(NOT _pio_env_section MATCHES "-D[ \t]*${_key}=([^\r\n]*)")
            message(FATAL_ERROR "[env:${RADPRO_PIO_ENV}] in ${RADPRO_PLATFORMIO_INI} does not define ${_key}")
        endif()
        string(STRIP "${CMAKE_MATCH_1}" _value)
        # Drop the shell quoting PlatformIO uses: '"en"' -> "en"
        if(_value MATCHES "^'(.*)'$")
            set(_value "${CMAKE_MATCH_1}")
        endif()
        set(RADPRO_PIO_${_key} "${_value}")
        list(APPEND RADPRO_LANGUAGE_DEFINITIONS "${_key}=${_value}")
    endforeach()
    # Some languages also enable extra apps, e.g.  -DAPP_CHESS
    string(REGEX MATCHALL "-D[ \t]*APP_[A-Z0-9_]+" _pio_apps "${_pio_env_section}")
    foreach(_app IN LISTS _pio_apps)
        string(REGEX REPLACE "^-D[ \t]*" "" _app "${_app}")
        list(APPEND RADPRO_LANGUAGE_DEFINITIONS "${_app}")
    endforeach()
    set(RADPRO_LANGUAGE_CONFIG_SOURCE "platformio.ini [env:${RADPRO_PIO_ENV}]")
else()
    # No PlatformIO environment for this board/language (e.g. the *_landscape
    # boards): derive the values from the display type instead.
    message(WARNING
        "No [env:${RADPRO_PIO_ENV}] section in ${RADPRO_PLATFORMIO_INI}; "
        "guessing FIRMWARE_SIZE and fonts from the board configuration.")

    if(RADPRO_BOARD_DEFINES MATCHES "DISPLAY_COLOR" AND RADPRO_BOARD_DEFINES MATCHES "DISPLAY_320X240" AND NOT RADPRO_BOARD_DEFINES MATCHES "DISPLAY_125PPI")
        set(_font_symbols "font_symbols_color.h")
        set(_font_large "font_large_color_115.h")
        set(_font_small "font_small_${RADPRO_LANGUAGE}_color_21.h")
        set(_font_medium "font_medium_${RADPRO_LANGUAGE}_color_32.h")
    elseif(RADPRO_BOARD_DEFINES MATCHES "DISPLAY_COLOR" AND RADPRO_BOARD_DEFINES MATCHES "DISPLAY_240X320")
        set(_font_symbols "font_symbols_color.h")
        set(_font_large "font_large_color_84.h")
        set(_font_small "font_small_${RADPRO_LANGUAGE}_color_21.h")
        set(_font_medium "font_medium_${RADPRO_LANGUAGE}_color_32.h")
    elseif(RADPRO_BOARD_DEFINES MATCHES "DISPLAY_COLOR" AND RADPRO_BOARD_DEFINES MATCHES "DISPLAY_125PPI")
        set(_font_symbols "font_symbols_color.h")
        set(_font_large "font_large_color_84.h")
        set(_font_small "font_small_${RADPRO_LANGUAGE}_color_16.h")
        set(_font_medium "font_medium_${RADPRO_LANGUAGE}_color_24.h")
    elseif(RADPRO_BOARD_DEFINES MATCHES "DISPLAY_MONOCHROME")
        set(_font_symbols "font_symbols_monochrome.h")
        set(_font_large "font_large_monochrome.h")
        set(_font_small "font_small_${RADPRO_LANGUAGE}_monochrome.h")
        set(_font_medium "font_medium_${RADPRO_LANGUAGE}_monochrome.h")
    else()
        message(FATAL_ERROR "Cannot determine fonts for board ${RADPRO_BOARD}")
    endif()

    set(RADPRO_PIO_FIRMWARE_SIZE "${RADPRO_FALLBACK_FIRMWARE_SIZE}")
    set(RADPRO_LANGUAGE_DEFINITIONS
        FIRMWARE_SIZE=${RADPRO_FALLBACK_FIRMWARE_SIZE}
        LANGUAGE="${RADPRO_LANGUAGE}"
        STRINGS="system/strings/${RADPRO_LANGUAGE}.h"
        FONT_SYMBOLS="ui/fonts/${_font_symbols}"
        FONT_LARGE="ui/fonts/${_font_large}"
        FONT_SMALL="ui/fonts/${_font_small}"
        FONT_MEDIUM="ui/fonts/${_font_medium}"
    )
    set(RADPRO_LANGUAGE_CONFIG_SOURCE "fallback (derived from board configuration)")
endif()

# ============================================================================
# Source Collection
# ============================================================================

# Collect all C sources
file(GLOB_RECURSE RADPRO_C_SOURCES CONFIGURE_DEPENDS
    "${RADPRO_SOURCE_DIR}/src/*.c"
)
list(FILTER RADPRO_C_SOURCES EXCLUDE REGEX ".*/src/sdl/.*")

# Collect library sources
file(GLOB_RECURSE RADPRO_LIB_SOURCES CONFIGURE_DEPENDS
    "${RADPRO_SOURCE_DIR}/lib/mcu-renderer/*.c"
    "${RADPRO_SOURCE_DIR}/lib/mcu-max/*.c"
    "${RADPRO_SOURCE_DIR}/lib/qfplib/*.c"
    "${RADPRO_SOURCE_DIR}/lib/stm32/*.c"
)

# Add USB library if needed
if(RADPRO_INCLUDE_USB)
    file(GLOB USB_C_SOURCES CONFIGURE_DEPENDS
        "${RADPRO_SOURCE_DIR}/lib/libusb_stm32/*.c"
    )
    list(APPEND RADPRO_LIB_SOURCES ${USB_C_SOURCES})
endif()

# Collect all assembly sources
file(GLOB_RECURSE RADPRO_ASM_SOURCES CONFIGURE_DEPENDS
    "${RADPRO_SOURCE_DIR}/src/*.[sS]"
)
list(FILTER RADPRO_ASM_SOURCES EXCLUDE REGEX ".*/src/sdl/.*")

file(GLOB_RECURSE RADPRO_LIB_ASM_SOURCES CONFIGURE_DEPENDS
    "${RADPRO_SOURCE_DIR}/lib/qfplib/*.[sS]"
)

# Add USB assembly if needed
if(RADPRO_INCLUDE_USB)
    file(GLOB USB_ASM_SOURCES CONFIGURE_DEPENDS
        "${RADPRO_SOURCE_DIR}/lib/libusb_stm32/*.[sS]"
    )
    list(APPEND RADPRO_LIB_ASM_SOURCES ${USB_ASM_SOURCES})
endif()

# ============================================================================
# Executable Target
# ============================================================================

add_executable(radpro
    ${RADPRO_C_SOURCES}
    ${RADPRO_LIB_SOURCES}
    ${RADPRO_ASM_SOURCES}
    ${RADPRO_LIB_ASM_SOURCES}
)

# ============================================================================
# CMSIS Headers (Vendored)
# ============================================================================

# Use vendored CMSIS headers instead of PlatformIO packages
set(CMSIS_VENDOR_DIR "${CMAKE_SOURCE_DIR}/vendor/cmsis")
set(CMSIS_INCLUDE_DIRS "")

# Determine which CMSIS device headers to use based on MCU family
if(RADPRO_BOARD_JSON_DEFINES MATCHES "STM32F0")
    set(CMSIS_DEVICE_DIR "${CMSIS_VENDOR_DIR}/stm32f0")
    set(CMSIS_FAMILY "STM32F0")
elseif(RADPRO_BOARD_JSON_DEFINES MATCHES "STM32F1")
    set(CMSIS_DEVICE_DIR "${CMSIS_VENDOR_DIR}/stm32f1")
    set(CMSIS_FAMILY "STM32F1")
elseif(RADPRO_BOARD_JSON_DEFINES MATCHES "STM32F2")
    set(CMSIS_DEVICE_DIR "${CMSIS_VENDOR_DIR}/stm32f2")
    set(CMSIS_FAMILY "STM32F2")
elseif(RADPRO_BOARD_JSON_DEFINES MATCHES "STM32F3")
    set(CMSIS_DEVICE_DIR "${CMSIS_VENDOR_DIR}/stm32f3")
    set(CMSIS_FAMILY "STM32F3")
elseif(RADPRO_BOARD_JSON_DEFINES MATCHES "STM32F4")
    set(CMSIS_DEVICE_DIR "${CMSIS_VENDOR_DIR}/stm32f4")
    set(CMSIS_FAMILY "STM32F4")
elseif(RADPRO_BOARD_JSON_DEFINES MATCHES "STM32F7")
    set(CMSIS_DEVICE_DIR "${CMSIS_VENDOR_DIR}/stm32f7")
    set(CMSIS_FAMILY "STM32F7")
elseif(RADPRO_BOARD_JSON_DEFINES MATCHES "STM32G0")
    set(CMSIS_DEVICE_DIR "${CMSIS_VENDOR_DIR}/stm32g0")
    set(CMSIS_FAMILY "STM32G0")
elseif(RADPRO_BOARD_JSON_DEFINES MATCHES "STM32L0")
    set(CMSIS_DEVICE_DIR "${CMSIS_VENDOR_DIR}/stm32l0")
    set(CMSIS_FAMILY "STM32L0")
elseif(RADPRO_BOARD_JSON_DEFINES MATCHES "STM32L4")
    set(CMSIS_DEVICE_DIR "${CMSIS_VENDOR_DIR}/stm32l4")
    set(CMSIS_FAMILY "STM32L4")
else()
    message(FATAL_ERROR "Unknown STM32 family. Cannot determine CMSIS device headers to use.")
endif()

# Check if vendored CMSIS headers exist
set(CMSIS_CORE_DIR "${CMSIS_VENDOR_DIR}/core/Include")
set(CMSIS_DEVICE_INCLUDE_DIR "${CMSIS_DEVICE_DIR}/Include")

if(NOT EXISTS "${CMSIS_CORE_DIR}")
    message(FATAL_ERROR
        "Vendored CMSIS core headers not found at: ${CMSIS_CORE_DIR}\n"
        "Please run 'tools/vendor-cmsis.sh' or follow instructions in VENDOR_CMSIS_INSTRUCTIONS.md"
    )
endif()

if(NOT EXISTS "${CMSIS_DEVICE_INCLUDE_DIR}")
    message(FATAL_ERROR
        "Vendored CMSIS device headers for ${CMSIS_FAMILY} not found at: ${CMSIS_DEVICE_INCLUDE_DIR}\n"
        "Please run 'tools/vendor-cmsis.sh' or follow instructions in VENDOR_CMSIS_INSTRUCTIONS.md"
    )
endif()

# Add CMSIS include directories
list(APPEND CMSIS_INCLUDE_DIRS "${CMSIS_CORE_DIR}")
list(APPEND CMSIS_INCLUDE_DIRS "${CMSIS_DEVICE_INCLUDE_DIR}")

message(STATUS "Using vendored CMSIS headers:")
message(STATUS "  Core:   ${CMSIS_CORE_DIR}")
message(STATUS "  Device: ${CMSIS_DEVICE_INCLUDE_DIR} (${CMSIS_FAMILY})")

# CMSIS startup and system files (what PlatformIO's "cmsis" framework adds).
# The startup file provides the vector table (g_pfnVectors in .isr_vector) and
# weak default handlers; Rad Pro overrides Reset_Handler, SysTick_Handler etc.
# Without it, no vector table is emitted and LTO discards all interrupt handlers.
if(NOT RADPRO_BOARD_PRODUCT_LINE)
    message(FATAL_ERROR "No product_line in ${RADPRO_BOARD_JSON_PATH}")
endif()
string(TOLOWER "${RADPRO_BOARD_PRODUCT_LINE}" _product_line_lower)
string(TOLOWER "${CMSIS_FAMILY}" _cmsis_family_lower)
set(CMSIS_STARTUP_FILE "${CMSIS_DEVICE_DIR}/Templates/gcc/startup_${_product_line_lower}.s")
set(CMSIS_SYSTEM_FILE "${CMSIS_DEVICE_DIR}/Templates/system_${_cmsis_family_lower}xx.c")
foreach(_cmsis_file "${CMSIS_STARTUP_FILE}" "${CMSIS_SYSTEM_FILE}")
    if(NOT EXISTS "${_cmsis_file}")
        message(FATAL_ERROR "CMSIS source not found: ${_cmsis_file}")
    endif()
endforeach()
# The ST startup files use the .s extension but must go through the GCC driver as assembly
set_source_files_properties("${CMSIS_STARTUP_FILE}" PROPERTIES LANGUAGE ASM)
target_sources(radpro PRIVATE "${CMSIS_STARTUP_FILE}" "${CMSIS_SYSTEM_FILE}")
message(STATUS "  Startup: ${CMSIS_STARTUP_FILE}")
message(STATUS "  System:  ${CMSIS_SYSTEM_FILE}")

# Include directories
target_include_directories(radpro PRIVATE
    "${RADPRO_SOURCE_DIR}/src"
    "${RADPRO_SOURCE_DIR}/lib"
    "${RADPRO_SOURCE_DIR}/lib/mcu-renderer"
    "${RADPRO_SOURCE_DIR}/lib/mcu-max"
    "${RADPRO_SOURCE_DIR}/lib/qfplib"
    "${RADPRO_SOURCE_DIR}/lib/stm32"
    ${CMSIS_INCLUDE_DIRS}
)

# Add USB library include directory if USB is enabled
if(RADPRO_INCLUDE_USB)
    target_include_directories(radpro PRIVATE
        "${RADPRO_SOURCE_DIR}/lib/libusb_stm32"
    )
endif()

# Compile definitions
target_compile_definitions(radpro PRIVATE
    ${RADPRO_BOARD_DEFINES}
    ${RADPRO_LANGUAGE_DEFINITIONS}
)

# Compile options
target_compile_options(radpro PRIVATE
    -Os
    -flto
    -ffunction-sections
    -fdata-sections
    -fno-common
    -Wall
    ${RADPRO_BOARD_COMPILE_OPTIONS}
)

# Link options
target_link_options(radpro PRIVATE
    -nostdlib
    -flto
    # LTO code generation happens at link time; override the -O3 that
    # CMAKE_C_FLAGS_RELEASE puts on the link line (PlatformIO links with -Os)
    -Os
    -Wl,--gc-sections
    -Wl,-Map=${CMAKE_BINARY_DIR}/radpro.map
    ${RADPRO_BOARD_COMPILE_OPTIONS}
    ${RADPRO_BOARD_LINK_OPTIONS}
)

# Set linker script
if(NOT EXISTS "${RADPRO_BOARD_LINKER_SCRIPT}")
    message(FATAL_ERROR "Linker script not found: ${RADPRO_BOARD_LINKER_SCRIPT}")
endif()
target_link_options(radpro PRIVATE "-T${RADPRO_BOARD_LINKER_SCRIPT}")
set_target_properties(radpro PROPERTIES LINK_DEPENDS "${RADPRO_BOARD_LINKER_SCRIPT}")

# ============================================================================
# Post-Build Steps
# ============================================================================

# Find required tools
find_program(ARM_NONE_EABI_OBJCOPY arm-none-eabi-objcopy)
find_program(ARM_NONE_EABI_SIZE arm-none-eabi-size)
find_program(ARM_NONE_EABI_OBJDUMP arm-none-eabi-objdump)

if(NOT ARM_NONE_EABI_OBJCOPY)
    message(FATAL_ERROR "Required tool 'arm-none-eabi-objcopy' not found in PATH")
endif()

# Generate binary file
add_custom_command(TARGET radpro POST_BUILD
    COMMAND ${ARM_NONE_EABI_OBJCOPY} -O binary $<TARGET_FILE:radpro> ${CMAKE_BINARY_DIR}/${RADPRO_BOARD}.bin
    BYPRODUCTS ${CMAKE_BINARY_DIR}/${RADPRO_BOARD}.bin
    COMMENT "Generating ${RADPRO_BOARD}.bin"
)

# Generate hex file
add_custom_command(TARGET radpro POST_BUILD
    COMMAND ${ARM_NONE_EABI_OBJCOPY} -O ihex $<TARGET_FILE:radpro> ${CMAKE_BINARY_DIR}/${RADPRO_BOARD}.hex
    BYPRODUCTS ${CMAKE_BINARY_DIR}/${RADPRO_BOARD}.hex
    COMMENT "Generating ${RADPRO_BOARD}.hex"
)

# Display size information
if(ARM_NONE_EABI_SIZE)
    add_custom_command(TARGET radpro POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E echo ""
        COMMAND ${CMAKE_COMMAND} -E echo "========================================="
        COMMAND ${CMAKE_COMMAND} -E echo "Size information:"
        COMMAND ${CMAKE_COMMAND} -E echo "========================================="
        COMMAND ${ARM_NONE_EABI_SIZE} $<TARGET_FILE:radpro>
        COMMENT "Size report"
    )
else()
    message(WARNING "arm-none-eabi-size not found: size report will be skipped")
endif()

# Display build success message
add_custom_command(TARGET radpro POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E echo ""
    COMMAND ${CMAKE_COMMAND} -E echo "========================================="
    COMMAND ${CMAKE_COMMAND} -E echo "Build completed successfully!"
    COMMAND ${CMAKE_COMMAND} -E echo "========================================="
    COMMAND ${CMAKE_COMMAND} -E echo "Output files in: ${CMAKE_BINARY_DIR}"
    COMMAND ${CMAKE_COMMAND} -E echo "  ${RADPRO_BOARD}.elf (ELF)"
    COMMAND ${CMAKE_COMMAND} -E echo "  ${RADPRO_BOARD}.bin (Binary)"
    COMMAND ${CMAKE_COMMAND} -E echo "  ${RADPRO_BOARD}.hex (Intel HEX)"
    COMMAND ${CMAKE_COMMAND} -E echo "  radpro.map (Linker map)"
    COMMAND ${CMAKE_COMMAND} -E echo ""
    COMMAND ${CMAKE_COMMAND} -E echo "Flash with:"
    COMMAND ${CMAKE_COMMAND} -E echo "  st-flash write ${RADPRO_BOARD}.bin ${RADPRO_FIRMWARE_BASE}"
    COMMAND ${CMAKE_COMMAND} -E echo "========================================="
    COMMENT "Build summary"
)

# Set output name
set_target_properties(radpro PROPERTIES
    OUTPUT_NAME "${RADPRO_BOARD}"
    SUFFIX ".elf"
)

# ============================================================================
# Build Summary
# ============================================================================

message("")
message("=========================================")
message("  RadPro Firmware Build Configuration")
message("=========================================")
message("  Board:           ${RADPRO_BOARD}")
message("  Language:        ${RADPRO_LANGUAGE}")
message("  Firmware size:   ${RADPRO_PIO_FIRMWARE_SIZE}")
message("  Lang/font from:  ${RADPRO_LANGUAGE_CONFIG_SOURCE}")
message("  CPU:             ${RADPRO_BOARD_CPU}")
message("  F_CPU:           ${RADPRO_BOARD_F_CPU}")
message("  Linker script:   ${RADPRO_BOARD_LINKER_SCRIPT}")
message("  Flash address:   ${RADPRO_FIRMWARE_BASE}")
message("  USB enabled:     ${RADPRO_INCLUDE_USB}")
list(LENGTH RADPRO_C_SOURCES _c_count)
list(LENGTH RADPRO_LIB_SOURCES _lib_count)
math(EXPR _total_c "${_c_count} + ${_lib_count}")
message("  C sources:       ${_total_c} files")
message("  Output dir:      ${CMAKE_BINARY_DIR}")
message("=========================================")
message("")

