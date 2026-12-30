cmake_minimum_required(VERSION 3.24)

project(MM1 VERSION 0.1.0 LANGUAGES CXX)

include(FetchContent)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

FetchContent_Declare(
    JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG 8.0.6
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(JUCE)

juce_add_plugin(MM1
    COMPANY_NAME "Hunterice Records"
    BUNDLE_ID "com.huntericerecords.mm1"
    PLUGIN_MANUFACTURER_CODE Hntr
    PLUGIN_CODE Mm01
    PRODUCT_NAME "Hunterice Records MM1"
    DESCRIPTION "Mastering and Mixing Studio"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE
    FORMATS VST3
)

# The original chassis PNG is larger than the GitHub connector's safe upload limit.
# Fetch the immutable source revision only when the local asset is absent.
set(MM1_CHASSIS_ASSET "${CMAKE_CURRENT_SOURCE_DIR}/Assets/MM1 корпус .png")
if(NOT EXISTS "${MM1_CHASSIS_ASSET}")
    file(MAKE_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/Assets")
    file(DOWNLOAD
        "https://raw.githubusercontent.com/Hunterice349/Hunterice-Records---MM1/f9e20995487474103af2cf928d3112e2a6a77c5a/Assets/MM1%20%D0%BA%D0%BE%D1%80%D0%BF%D1%83%D1%81%20.png"
        "${MM1_CHASSIS_ASSET}"
        STATUS MM1_CHASSIS_DOWNLOAD_STATUS
        TLS_VERIFY ON
    )
    list(GET MM1_CHASSIS_DOWNLOAD_STATUS 0 MM1_CHASSIS_DOWNLOAD_CODE)
    if(NOT MM1_CHASSIS_DOWNLOAD_CODE EQUAL 0)
        list(GET MM1_CHASSIS_DOWNLOAD_STATUS 1 MM1_CHASSIS_DOWNLOAD_MESSAGE)
        message(FATAL_ERROR "Failed to download MM1 chassis asset: ${MM1_CHASSIS_DOWNLOAD_MESSAGE}")
    endif()
endif()

juce_add_binary_data(MM1Assets
    SOURCES
        "Assets/MM1 корпус .png"
        "Assets/Ручка.png"
        "Assets/Стрелка VU экрана MM1 (1).png"
    HEADER_NAME MM1Assets.h
    NAMESPACE MM1Assets
)

juce_generate_juce_header(MM1)

target_sources(MM1
    PRIVATE
        Source/AudioEngine/AudioEngine.cpp
        Source/Plugin/PluginProcessor.cpp
        Source/Plugin/PluginEditor.cpp
)

target_include_directories(MM1 PRIVATE Source)
target_compile_features(MM1 PRIVATE cxx_std_20)

target_compile_definitions(MM1
    PUBLIC
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0
)

target_link_libraries(MM1
    PRIVATE
        MM1Assets
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags
)

if(MSVC)
    target_compile_options(MM1 PRIVATE /W4 /permissive-)
endif()
