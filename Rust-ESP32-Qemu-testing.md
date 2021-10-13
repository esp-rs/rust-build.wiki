WIP: document

rust-esp32-std-hello compiled for esp32 in qemu - https://github.com/espressif/qemu/wiki .

It requires small amount of wiring to locate bootloader.bin:

```
cargo install cargo-espflash --git https://github.com/esp-rs/espflash.git --branch direct-boot
cargo +esp espflash save-image app.bin --release
esptool.py --chip esp32 merge_bin --output result.bin --fill-flash-size 4MB 0x1000 target/xtensa-esp32-espidf/release/build/esp-idf-sys-619cad17244d79f5/out/esp-idf/.pio/build/release/bootloader.bin  0x8000 target/xtensa-esp32-espidf/release/build/esp-idf-sys-619cad17244d79f5/out/esp-idf/.pio/build/release/partitions.bin  0x10000  app.bin --flash_mode dio --flash_freq 40m --flash_size 2MB
qemu-system-xtensa -nographic -machine esp32 -drive file=result.bin,if=mtd,format=raw
```

The build is in release mode, because in debug mode the bootloader binary was too big for 0x8000-0x10000.