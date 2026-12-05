# KlipperLCD (Artillery Sidewinder X4 Pro)

Python service that connects the stock **Artillery Sidewinder X4 Pro** TJC/Nextion touchscreen to Klipper and Moonraker on the printer's onboard SBC (`sw-x4`).

Forked from [`yayuuu/KlipperLCD`](https://github.com/yayuuu/KlipperLCD) (originally based on [`joakimtoe/KlipperLCD`](https://github.com/joakimtoe/KlipperLCD)) and adapted for the Artillery Sidewinder X4 Pro running [`eazrael/MainsailOS`](https://github.com/eazrael/MainsailOS).

## Look and feel
<p float="left">
    <img src="img/boot_screen.PNG" height="400">
    <img src="img/main_screen.PNG" height="400">
    <img src="img/about_screen.PNG" height="400">
</p>

## Requirements
* **Artillery Sidewinder X4 Pro** with its stock TJC/Nextion touch screen wired to the onboard UART (`/dev/ttyS1`).
* **Armbian MainsailOS** for the Sidewinder X4 ([`eazrael/MainsailOS`](https://github.com/eazrael/MainsailOS) / [setup wiki](https://wiki.evilazrael.de/en/artillery-sidewinder-x4-mainsail)) with Klipper, Moonraker, and Mainsail/nginx running on port `80`.
* Python 3 dependencies: `pyserial`, `pillow`, and `requests`.

## Update the LCD screen firmware
1. Copy `LCD/20240129.tft` to the root of a FAT32-formatted micro-SD card (the HMI project source is `LCD/LCD_program.HMI`).
2. Power off the printer and remove the LCD back cover to access the screen's micro-SD slot.
3. Insert the micro-SD card into the LCD's card slot.
4. Power on the printer and wait for the screen to display `Update Successed!`, then power off and remove the card.

## Setup & Installation

### 1. Verify Klipper socket API
Ensure Klipper's Unix domain socket (`-a /home/pi/printer_data/comms/klippy.sock`) is enabled in `~/printer_data/systemd/klipper.env`:

```bash
cat ~/printer_data/systemd/klipper.env
```

Expected output includes:

```text
KLIPPER_ARGS="/home/pi/klipper/klippy/klippy.py /home/pi/printer_data/config/printer.cfg -l /home/pi/printer_data/logs/klippy.log -I /home/pi/printer_data/comms/klippy.serial -a /home/pi/printer_data/comms/klippy.sock"
```

### 2. Install dependencies
```bash
sudo apt-get update
sudo apt-get install -y git python3-serial python3-pil python3-requests
```

### 3. Clone the repository
```bash
cd /home/pi
git clone https://github.com/mbondos/KlipperLCD.git
cd KlipperLCD
```

### 4. Configure UART and Moonraker API key
* `main.py` is preconfigured for the Sidewinder X4 Pro onboard UART (`"/dev/ttyS1"` at `115200` baud). If using a USB-to-UART adapter instead, change it to `"/dev/ttyUSB0"` (or your adapter's device path).
* Moonraker is accessed over `http://127.0.0.1:80` (proxied by nginx). If Moonraker requires an API key, either set the `MOONRAKER_API_KEY` environment variable or save the key in an untracked `.moonraker_api_key` file next to `main.py`:

```bash
printf '%s\n' '<your-moonraker-api-key>' > /home/pi/KlipperLCD/.moonraker_api_key
chmod 600 /home/pi/KlipperLCD/.moonraker_api_key
```

### 5. Test manually
```bash
python3 /home/pi/KlipperLCD/main.py
```

### 6. Install and enable the systemd service
If your path or user differs from `/home/pi/KlipperLCD/main.py` and `pi`, adjust `KlipperLCD.service` before copying it:

```bash
sudo chmod +x /home/pi/KlipperLCD/main.py
sudo cp /home/pi/KlipperLCD/KlipperLCD.service /etc/systemd/system/KlipperLCD.service
sudo chmod 644 /etc/systemd/system/KlipperLCD.service
sudo systemctl daemon-reload
sudo systemctl enable --now KlipperLCD.service
```

Runtime logs are written to `/tmp/KlipperLCD.log`.

## Console
The console is enabled by default and can be accessed by clicking the top center of the main screen or by clicking the thumbnail area while printing.

It allows sending G-code commands and displays responses and messages from Klipper.

<p float="left">
    <img src="img/console.PNG" height="400">
    <img src="img/console_key.PNG" height="400">
    <img src="img/console_num.PNG" height="400">
</p>

## Thumbnails
KlipperLCD supports G-code thumbnails read from `~/printer_data/gcodes` (`; thumbnail begin` / `; thumbnail end` blocks).

Follow this guide to enable thumbnails in your slicer: https://klipperscreen.readthedocs.io/en/latest/Thumbnails/

<p float="left">
    <img src="img/thumb1.png" height="400">
    <img src="img/thumb2.png" height="400">
</p>
