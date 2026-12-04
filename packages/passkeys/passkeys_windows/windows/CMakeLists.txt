cmake_minimum_required(VERSION 3.15)
set(PROJECT_NAME "passkeys_windows")
project(${PROJECT_NAME} LANGUAGES CXX)

# This value is used when generating builds using this plugin, so it must
# not be changed
set(PLUGIN_NAME "passkeys_windows_plugin")

add_library(${PLUGIN_NAME} SHARED
  "passkeys_windows.cpp"
  "passkeys_windows_plugin.cpp"
  "webauthn_helper.cpp"
  "messages.g.cpp"
)

apply_standard_settings(${PLUGIN_NAME})
set_target_properties(${PLUGIN_NAME} PROPERTIES
  CXX_VISIBILITY_PRESET hidden)
target_compile_definitions(${PLUGIN_NAME} PRIVATE FLUTTER_PLUGIN_IMPL)
target_include_directories(${PLUGIN_NAME} INTERFACE
  "${CMAKE_CURRENT_SOURCE_DIR}/include")
target_include_directories(${PLUGIN_NAME} PRIVATE
  "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(${PLUGIN_NAME} PRIVATE
  flutter
  flutter_wrapper_plugin
  WebAuthN
  crypt32
  bcrypt
  ole32
  delayimp
)

# webauthn.dll is delay-loaded so this plugin DLL does not force-resolve its
# exports when the host app loads it at process startup. On Windows builds older
# than 10 1903 (and some Server / LTSC SKUs) webauthn.dll is missing
# WebAuthNIsUserVerifyingPlatformAuthenticatorAvailable and other API-v1 entry
# points; with eager (load-time) linking the loader aborts the whole app with
# "Entry Point Not Found" before Dart runs. Delay-loading defers resolution to
# the first WebAuthN call, so the app launches everywhere and only an actual
# passkey operation on an unsupported OS fails (catchably, as an SEH exception)
# instead of taking the process down at startup. `delayimp` above provides the
# delay-load helper runtime that /DELAYLOAD requires.
target_link_options(${PLUGIN_NAME} PRIVATE "/DELAYLOAD:webauthn.dll")

# List of absolute paths to libraries that should be bundled with the plugin
set(passkeys_windows_bundled_libraries
  ""
  PARENT_SCOPE
)
