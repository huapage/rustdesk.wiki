
The document in https://rustdesk.com/docs/en/dev/build/windows/ is for sciter version.
For Flutter version, can refer to the nightly build log. ( Can download from https://github.com/rustdesk/rustdesk/actions ).

<img width="804" alt="RustDesk_nightly_build_log_download" src="https://github.com/user-attachments/assets/f41deb67-d299-4157-9425-3cac06cc19ad" />

Sample log:
[logs_34201099513.zip](https://github.com/user-attachments/files/18751979/logs_34201099513.zip)

git checkout https://github.com/rustdesk/rustdesk.git --recursive
rust and vcpkg installation is similar to the sciter version one, but need to specify the exact version.

1. rust version can use 1.75.0.

2. vcpkg install need to run in rustdesk source code root folder, since there is a vcpkg.json file to define the versions of different modules.

3. Need to generate bridge
%USERPROFILE%\.cargo\bin\flutter_rust_bridge_codegen --rust-input .\src\flutter_ffi.rs --dart-output .\flutter\lib\generated_bridge.dart --c-output .\src\bridge_generated.h

If generate failed can try the following commands in rustdesk\flutter folder.
call flutter pub upgrade
call flutter clean
call flutter pub cache clean
call flutter pub get
A flutter\.dart_tool folder will be created. 
The following files will be generated:
(
src\bridge_generated.rs
src\bridge_generated.io.rs
flutter\lib\generated_bridge.dart
flutter\lib\generated_bridge.freezed.dart
)

4. Can use the following command to build:
python3 ./build.py --portable --hwcodec --flutter --vram --skip-portable-pack
( in windows can copy python.exe to python3.exe if you already installed python3 )
