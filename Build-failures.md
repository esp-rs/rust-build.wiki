This page tracks different build failures.

## ivmarkov/rust-esp32-std-hello

### Windows x64

- status: :heavy_check_mark:
- command: cargo +esp build
- .cargo/config.toml: `target = "xtensa-esp32-none-elf"`
- ESP-IDF: `[not activated | 4.4 ]`

```
error: failed to run custom build command for `esp-idf-sys v0.20.5`

Caused by:
  process didn't exit successfully: `C:\projects\rust-esp32-std-hello\target\debug\build\esp-idf-sys-b17690805dfb89e3\build-script-build` (exit code: 1)
  --- stdout
  Found compatible PlatformIO Core 5.2.0 -> C:\.platformio\penv\Scripts\platformio.exe
  cargo:rerun-if-changed=.\patches\master_missing_xtensa_atomics_fix.diff
  cargo:rerun-if-changed=.\patches\missing_xtensa_atomics_fix.diff
  cargo:rerun-if-changed=.\patches\ping_setsockopt_fix.diff
  cargo:rerun-if-changed=.\patches\pthread_destructor_fix.diff
  cargo:rerun-if-changed=C:\projects\rust-esp32-std-hello\.\sdkconfig.defaults
  cargo:rerun-if-changed=C:\projects\rust-esp32-std-hello\.\sdkconfig.defaults.esp32s2
  Warning! Ignore unknown configuration option `patches` in section [env]
  Processing debug (board: esp32cam; platform: espressif32; framework: espidf)
  --------------------------------------------------------------------------------
  Verbose mode can be enabled via `-v, --verbose` option
  CONFIGURATION: https://docs.platformio.org/page/boards/espressif32/esp32cam.html
  PLATFORM: Espressif 32 (3.2.0) > AI Thinker ESP32-CAM
  HARDWARE: ESP32 240MHz, 320KB RAM, 4MB Flash
  DEBUG: Current (esp-prog) External (esp-prog, iot-bus-jtag, jlink, minimodule, olimex-arm-usb-ocd, olimex-arm-usb-ocd-h, olimex-arm-usb-tiny-h, olimex-jtag-tiny, tumpa)
  PACKAGES:
   - framework-espidf 3.40200.210118 (4.2.0)
   - tool-cmake 3.16.4
   - tool-esptoolpy 1.30000.201119 (3.0.0)
   - tool-idf 1.0.1
   - tool-mconf 1.4060000.20190628 (406.0.0)
   - tool-ninja 1.9.0
   - toolchain-esp32ulp 1.22851.191205 (2.28.51)
   - toolchain-xtensa32 2.80400.210211 (8.4.0)
  Reading CMake configuration...
  LDF: Library Dependency Finder -> http://bit.ly/configure-pio-ldf
  LDF Modes: Finder ~ chain, Compatibility ~ soft
  Found 0 compatible libraries
  Scanning dependencies...
  No dependencies
  Building in debug mode
  Retrieving maximum program size .pio\build\debug\firmware.elf
  Checking size .pio\build\debug\firmware.elf
  Advanced Memory Usage is available via "PlatformIO Home > Project Inspect"
  RAM:   [          ]   3.2% (used 10412 bytes from 327680 bytes)
  Flash: [=         ]  14.3% (used 149988 bytes from 1048576 bytes)
  ========================= [SUCCESS] Took 11.40 seconds =========================

  Environment    Status    Duration
  -------------  --------  ------------
  debug          SUCCESS   00:00:11.399
  ========================= 1 succeeded in 00:00:11.399 =========================

  --- stderr
  Error: Failed to read '"C:\\projects\\rust-esp32-std-hello\\target\\xtensa-esp32-espidf\\debug\\build\\esp-idf-sys-1151db16d64198a9\\out\\esp-idf\\sdkconfig.debug"'

  Caused by:
      The system cannot find the file specified. (os error 2)
```

- solution: delete `C:\.platformio` and restart the build

### macOS M1, Linux x86_64 OpenSUSE

- status: :heavy_check_mark:
- command: cargo +esp build
- .cargo/config.toml: `target = "xtensa-esp32-none-elf"`
- ESP-IDF: not activated

```
_IDF_COMP_SPI_FLASH_ENABLED", "-DESP_IDF_COMP_ESP_ADC_CAL_ENABLED", "-target", "xtensa"]
  error: toolchain 'stable-aarch64-apple-darwin' is not installed
  Error: Command '"rustup" "run" "stable" "rustfmt" "/Users/georgik/projects/rust-esp32-std-hello/target/xtensa-esp32-espidf/debug/build/esp-idf-sys-6b4e947e2d0197b6/out/bindings.rs"' failed with exit code Some(1).
```

- root cause: stable toolchain or rustfmt in stable toolchain not installed
- fixture:

```
rustup install stable
rustup component add rustfmt --toolchain=stable
```


### Linux x86_64

- status: :question:
- command: cargo +esp build
- .cargo/config.toml: `target = "xtensa-esp32-none-elf"`
- ESP-IDF: not activated

```
error: process didn't exit successfully: `rustc -vV` (exit status: 1)
--- stderr
error: 'rustc' is not installed for the toolchain 'esp'
note: this is a custom toolchain, which cannot use `rustup component add`
help: if you built this toolchain from source, and used `rustup toolchain link`, then you may be able to build the component with `x.py`
```

### macOS M1 - default Python not installed from Brew

- status: :question:
- new user without Python from Brew

```
     /Applications/Xcode.app/Contents/Developer/Library/Frameworks/Python3.framework/Versions/3.8/include/python3.8/Python.h:25:10: fatal error: 'stdio.h' file not found
      #include <stdio.h>
               ^~~~~~~~~
      1 error generated.
```


Solution for verification:

-  `xcode-select --install`
- `softwareupdate --install -a`

Verification result: failed, no change


### macOS x86_64 - Monterey 12.0.1

- status: :question:
Build fails:

```
   Compiling cfg-if v1.0.0
error: could not compile `core`

Caused by:
  process didn't exit successfully: `rustc --crate-name core --edition=2018 /Users/rust/.rustup/toolchains/esp-1.55.0-dev/lib/rustlib/src/rust/library/core/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts --crate-type lib --emit=dep-info,metadata,link -C opt-level=s -C embed-bitcode=no -C debuginfo=2 -C debug-assertions=on --cfg 'feature="panic_immediate_abort"' -C metadata=3772a7b1b490ef21 -C extra-filename=-3772a7b1b490ef21 --out-dir /Users/rust/rust-build/rust-esp32-std-demo/target/xtensa-esp32-espidf/debug/deps --target xtensa-esp32-espidf -C linker=ldproxy -Z force-unstable-if-unmarked -L dependency=/Users/rust/rust-build/rust-esp32-std-demo/target/xtensa-esp32-espidf/debug/deps -L dependency=/Users/rust/rust-build/rust-esp32-std-demo/target/debug/deps --cap-lints allow` (signal: 6, SIGABRT: process abort signal)
warning: build failed, waiting for other jobs to finish...
error: build failed
```

Issues:
- https://github.com/esp-rs/rust-build/issues/15
- https://github.com/rust-lang/cargo/issues/10022

### Windows x64

- status: :heavy_check_mark:
```
  Compiling cc v1.0.69
error: linker `link.exe` not found
  |
  = note: The system cannot find the file specified. (os error 2)

note: the msvc targets depend on the msvc linker but `link.exe` was not found

note: please ensure that VS 2013, VS 2015, VS 2017 or VS 2019 was installed with the Visual C++ option

error: could not compile `compiler_builtins` due to previous error
warning: build failed, waiting for other jobs to finish...
error: build failed
```

- reason: Missing MSVC C++ - see requirements in README
- solution: Run Visual Studio Community installer and select components: `MSVC v142 - VS 2019 C++ x64/86 build tools`, `Windows 10 SDK (10.0.19041.0)`

### OpenSUSE LEAP

- status: :question:
```
error: process didn't exit successfully: `rustc -vV` (exit status: 1)
--- stderr
/home/georgik/.rustup/toolchains/esp-1.56.0.1/bin/rustc: /lib64/libm.so.6: version `GLIBC_2.27' not found (required by /home/georgik/.rustup/toolchains/esp-1.56.0.1/lib/librustc_driver-2b0d03d7dda07d0e.so)
```

### Windows x64 - ldproxy error - xtensa-esp32s2-espidf

- status: :heavy_check_mark:
```
  = note: Running ldproxy
          Error: Linker C:\.platformio\packages\toolchain-xtensa32s2\bin\xtensa-esp32s2-elf-gcc.EXE failed: exit code: 1
          STDERR OUTPUT:
          xtensa-esp32s2-elf-gcc.EXE: error: CreateProcess: No such file or directory



warning: `rust-esp32-std-demo` (bin "rust-esp32-std-demo") generated 2 warnings
```

- solution: move the project to shorter path
- note: enabling Long Paths on Windows does not solve the problem, for some unknown reason pio build ignores it

# macOS M1 - greenlet dependency failure - native build

```
    building 'greenlet._greenlet' extension
      creating build/temp.macosx-12-arm64-3.9
      creating build/temp.macosx-12-arm64-3.9/src
      creating build/temp.macosx-12-arm64-3.9/src/greenlet
      clang -Wno-unused-result -Wsign-compare -Wunreachable-code -fno-common -dynamic -DNDEBUG -g -fwrapv -O3 -Wall -I/opt/homebrew/include -I/opt/homebrew/opt/openssl@1.1/include -I/opt/homebrew/opt/sqlite/include -I/Users/georgik/projects/rustzx-esp32/.espressif/python_env/idf4.3_py3.9_env/include -I/opt/homebrew/opt/python@3.9/Frameworks/Python.framework/Versions/3.9/include/python3.9 -c src/greenlet/greenlet.c -o build/temp.macosx-12-arm64-3.9/src/greenlet/greenlet.o
      In file included from src/greenlet/greenlet.c:11:
      In file included from src/greenlet/greenlet.h:8:
      /opt/homebrew/opt/python@3.9/Frameworks/Python.framework/Versions/3.9/include/python3.9/Python.h:25:10: fatal error: 'stdio.h' file not found
      #include <stdio.h>
               ^~~~~~~~~
      1 error generated.
      error: command '/Users/georgik/.espressif/tools/xtensa-esp32-elf-clang/esp-12.0.1-20210823-aarch64-apple-darwin/bin/clang' failed with exit code 1
      ----------------------------------------
```

# macOS M1 - cannot locate ldproxy linker - pio build

```
ff7f" "-Wl,--gc-sections" "-no-pie" "-nodefaultlibs"
  = note: Running ldproxy
          thread 'main' panicked at 'Cannot locate argument '--ldproxy-linker <linker>'', /Users/georgik/.cargo/registry/src/github.com-1ecc6299db9ec823/ldproxy-0.2.1/src/main.rs:44:13
          note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

- reason: missing build.rs

# Windows 11 - unable to find Python after update - native build

```
  error: components/xtensa/stdatomic.c: patch does not apply
  Error: Failed to locate python. Is python installed and in your $PATH?

  Caused by:
      The system cannot find the file specified. (os error 2)
```

- solution: Uninstall Python from Microsoft Store and install new version from the store. Clean/repair of installed Python does not help


# Windows 11 - can't find crate for `core` 

```
error[E0463]: can't find crate for `core`
  |
  = note: the `xtensa-esp32s3-espidf` target may not be installed
  = help: consider downloading the target with `rustup target add xtensa-esp32s3-espidf`
  = help: consider building the standard library from source with `cargo build -Zbuild-std`
```

- reason: missing toolchain nightly
- solution: `rustup install nightly`


# Windows 11 - git submodule long path problem 

- 82 characters base path + 41 characters of embuild path: /.embuild/espressif/esp-idf-release/v4.4
- discovered also for 52 characters
- path `C:\projects\test-rust-123456789012345678901234567890123456789012345678901234567890`
- error:

```
   * branch            9a8d34d8f698cad2c9468468b473e26a3dda51b9 -> FETCH_HEAD
  From https://github.com/espressif/tinyusb
   * branch              c4badd394eda18199c0196ed0be1e2d635f0a5f6 -> FETCH_HEAD
  fatal: No names found, cannot describe anything.
  fatal: No names found, cannot describe anything.
  fatal: No names found, cannot describe anything.
  fatal: No names found, cannot describe anything.
  fatal: No names found, cannot describe anything.
  CMake Warning in C:/projects/test-rust-123456789012345678901234567890123456789012345678901234567890/.embuild/espressif/esp-idf-release/v4.4/components/mbedtls/mbedtls/library/CMakeLists.txt:
    The object file directory

      C:/projects/test-rust-123456789012345678901234567890123456789012345678901234567890/target/xtensa-esp32-espidf/debug/build/esp-idf-sys-78f01fe1c17c1531/out/build/esp-idf/mbedtls/mbedtls/library/CMakeFiles/mbedcrypto.dir/./

    has 221 characters.  The maximum full path to an object file is 250
    characters (see CMAKE_OBJECT_PATH_MAX).  Object file

      __/__/port/aes/esp_aes_common.c.obj

    cannot be safely placed under this directory.  The build may not work
    correctly.

```

# Windows 11 - could not install esp-idf - native build

```
PS C:\Users\User\Desktop\rust-esp32-std-demo> cargo build --features native
   Compiling esp-idf-sys v0.29.1
error: failed to run custom build command for `esp-idf-sys v0.29.1`

Caused by:
  process didn't exit successfully: `C:\Users\User\Desktop\rust-esp32-std-demo\target\debug\build\esp-idf-sys-c4fbb40ab7323a68\build-script-build` (exit code: 1)
  --- stdout
  cargo:rerun-if-env-changed=ESP_IDF_TOOLS_INSTALL_DIR
  cargo:rerun-if-env-changed=ESP_IDF_VERSION
  cargo:rerun-if-env-changed=ESP_IDF_REPOSITORY
  cargo:rerun-if-env-changed=ESP_IDF_SDKCONFIG_DEFAULTS
  cargo:rerun-if-env-changed=ESP_IDF_SDKCONFIG
  cargo:rerun-if-env-changed=MCU
  PATH=C:\Users\User\Desktop\rust-esp32-std-demo\.embuild\espressif\esp-idf-v4.3.1\tools;%PATH%

  --- stderr
  Error: Could not install esp-idf

  Caused by:
      Command '"python" "C:\\Users\\User\\Desktop\\rust-esp32-std-demo\\.embuild\\espressif\\esp-idf-v4.3.1\\tools\\idf_tools.py" "--idf-path" "C:\\Users\\User\\Desktop\\rust-esp32-std-demo\\.embuild\\espressif\\esp-idf-v4.3.1" "--quiet" "--non-interactive" "install-python-env"' failed with exit code Some(1).

```

# Windows 10 -  inline assembly is not stable yet on this architecture

```
error[E0658]: inline assembly is not stable yet on this architecture                                                      --> C:\Users\JurajSadel\.cargo\registry\src\github.com-1ecc6299db9ec823\esp-idf-hal-0.32.5\src\cpu.rs:43:9               |                                                                                                                    43 |         asm!("rsr.prid {0}", "extui {0},{0},13,1", out(reg) core);                                                    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^                                                     |                                                                                                                       = note: see issue #72016 <https://github.com/rust-lang/rust/issues/72016> for more information                          = help: add `#![feature(asm_experimental_arch)]` to the crate attributes to enable 
```

# Linux aarch64 and Windows 10 - cmake error

```
 --- stderr
  CMake Warning:
    Manually-specified variables were not used by the project:

      CMAKE_TOOLCHAIN_FILE


  make: warning: -j4 forced in submake: resetting jobserver mode.
  CMake Error: The source "/home/jurajsadel/rust-esp32-std-demo/.embuild/espressif/esp-idf-v4.3.2/components/bootloader/subproject/CMakeLists.txt" does not match the source "/home/jurajsadel/rust-esp32-std-demo/.embuild/espressif/esp-idf-release/v4.4/components/bootloader/subproject/CMakeLists.txt" used to generate cache.  Re-run cmake with a different source directory.
  make[2]: *** [CMakeFiles/bootloader.dir/build.make:94: bootloader-prefix/src/bootloader-stamp/bootloader-configure] Error 1
  make[1]: *** [CMakeFiles/Makefile2:1801: CMakeFiles/bootloader.dir/all] Error 2
  make[1]: *** Waiting for unfinished jobs....
  make: *** [Makefile:136: all] Error 2
  thread 'main' panicked at '
  command did not execute successfully, got: exit status: 2

  build script failed, must exit now', /home/jurajsadel/.cargo/registry/src/github.com-1ecc6299db9ec823/cmake-0.1.48/src/lib.rs:975:5
```

# Linux aarch64 ESP_IDF_VERSION-release/v4.4 - cannot find type `TcpStream` in this scope

```
   --> src/main.rs:652:47
    |
652 |             async fn echo(stream: smol::Async<TcpStream>) -> smol::io::Result<()> {
    |                                               ^^^^^^^^^ not found in this scope
    |
help: consider importing one of these items
    |
525 |     use crate::TcpStream;
    |
525 |     use std::net::TcpStream;
    |

error[E0412]: cannot find type `TcpListener` in this scope
   --> src/main.rs:658:42
    |
658 |             let listener = smol::Async::<TcpListener>::bind(([0, 0, 0, 0], 8081))?;
    |                                          ^^^^^^^^^^^ not found in this scope
    |
help: consider importing one of these items
    |
525 |     use crate::TcpListener;
    |
525 |     use std::net::TcpListener;
    |
```


