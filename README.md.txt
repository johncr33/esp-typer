# 无线打字机
- 硬件：ESP32-S3 DevKitC-1 (N16R8)
- 固件：PlatformIO + Arduino, ARDUINO_USB_MODE=0
- 关键：setup 里 Keyboard.begin() 必须在 USB.begin() 之前
- 使用：手机连 Typer / 12345678 → 192.168.4.1
- 烧录：https://johncr33.github.io/esp-typer/
