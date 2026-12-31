cmake_minimum_required(VERSION 4.2)
project(MONOLITH VERSION 1.0.0 LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(JUCE_PATH "C:/JUCE" CACHE PATH "Carpeta de JUCE 9.0.6")
add_subdirectory(${JUCE_PATH} JUCE)

juce_add_plugin(MONOLITH
    PRODUCT_NAME "MONOLITH"
    COMPANY_NAME "MonolithAudio"
    PLUGIN_MANUFACTURER_CODE Mnau
    PLUGIN_CODE Mnlt
    FORMATS VST3 Standalone
    VST3_CATEGORIES Fx Distortion)

target_sources(MONOLITH PRIVATE Source/PluginProcessor.cpp Source/PluginEditor.cpp)
target_compile_definitions(MONOLITH PUBLIC
    JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_VST3_CAN_REPLACE_VST2=0)
target_link_libraries(MONOLITH
    PRIVATE juce::juce_audio_utils juce::juce_dsp
    PUBLIC juce::juce_recommended_config_flags juce::juce_recommended_lto_flags
           juce::juce_recommended_warning_flags)
