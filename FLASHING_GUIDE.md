# ESP32 MicroPython Flashing Guide

## Quick Start

### Step 1: Fix Permissions
```bash
sudo chmod 666 /dev/ttyUSB0
```

### Step 2: Flash MicroPython Firmware
```bash
source .venv/bin/activate
./.venv/bin/esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 460800 write-flash -z 0x1000 esp32-firmware.bin
```

**If connection fails:** Put ESP32 in bootloader mode (hold BOOT, tap EN, release BOOT), then retry.

### Step 3: Upload Code Files (rshell)
Wait 5-10 seconds after flashing completes, then:

```bash
source .venv/bin/activate
rshell --port /dev/ttyUSB0
cp main.py /pyboard/
cp settings.py /pyboard/
```

Then in rshell you can test run:
```
> repl
> exec(open('main.py').read())
```
Press `Ctrl+X` to exit REPL, then `Ctrl+D` to exit rshell.

**Note:** `main.py` runs automatically when ESP32 boots. Just press the EN button on the ESP32 to see it run.
## Troubleshooting

**Can't connect to ESP32:**
- Put ESP32 in bootloader mode (hold BOOT, tap EN, release BOOT)
- Check port: `ls /dev/ttyUSB*`
- Fix permissions: `sudo chmod 666 /dev/ttyUSB0`

**Flash fails:**
- Try lower baud rate: replace `--baud 460800` with `--baud 115200`
- If completely stuck, erase flash first:
  ```bash
  ./.venv/bin/esptool.py --port /dev/ttyUSB0 erase-flash
  ```
  Then reflash with Step 2.

**Upload fails (ampy error):**
- Make sure firmware was successfully flashed (look for "Hash of data verified" in Step 2)
- Wait longer (10-15 seconds) after flashing before uploading
- Try erasing and reflashing (see above)

**rshell hangs:**
- Close any other serial monitors using the port
- Use the venv tools: `source .venv/bin/activate` then `rshell --port /dev/ttyUSB0`
- Optional alternative uploader (ampy):
  ```bash
  source .venv/bin/activate
  pip install adafruit-ampy  # one-time
  ampy --port /dev/ttyUSB0 put main.py settings.py
  ```

## Expected Output

**Successful Flashing:**
```
Connected to ESP32 on /dev/ttyUSB0:
Chip type:          ESP32-D0WD-V3 (revision v3.1)
...
Hash of data verified.
Hard resetting via RTS pin...
```

If you see "Hash of data verified", the flash was successful!
