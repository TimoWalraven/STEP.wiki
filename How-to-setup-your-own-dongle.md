# Introduction

This is an explainer on how to set up the STEP dongle for yourself. Although it was intended to be easy to follow, some programming proficiency would be recommended. It is mainly focussed on Windows users, but should be followable from other operating systems as well. For any questions, feel free to contact the STEP team or open an issue.

# Requirements
To start this guide, please make sure your preparation meet these requirements:
## shopping list 🛒
- [ ] [Raspberry Pi Zero (2)W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)
- [ ] [Micro USB cable](https://www.kiwi-electronics.com/en/microusb-cable-usb-a-to-micro-b-15cm-3240?search=goobay)
- [ ] [Micro-SD card 8+ GB](https://www.amazon.nl/SanDisk-microSDHC-Memory-Adapter-Performance/dp/B08J4HJ98L?th=1)
- [ ] (optional) Print a [case](https://www.printables.com/model/84138-pi-zero-2-slim-case) or [buy one](https://elektronicavoorjou.nl/product/raspberry-pi-zero-behuizing/).
- [ ] Nintendo Wii Balance Board, which is offered at low cost in most thrift stores or [online](https://www.marktplaats.nl/q/wii+balance+board/) (Netherlands specific). The board also needs 4 AA batteries. 
## software 💾
- [ ] Downloaded/cloned the [python file](https://github.com/TimoWalraven/STEP/blob/main/PI/step_pi_sender.py)
- [ ] Download and install the [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
## other 🛜
- [ ] Make sure you have access to a Wi-Fi network that both your machine and the Pi can connect to.

# Setting up the Pi dongle
STEP uses a headless setup for the dongle. This means that there is no graphical interface. This makes the first setup a bit more tricky, but is more efficient during usage of the dongle. 
## 1. Flashing the image

✅ checklist
- [ ] The Micro-SD card is inserted in your computer.
- [ ] The Micro-SD card is formatted and has no partitions. (you can check this with the Disk Management utility on Windows)
- [ ] You have installed and opened the Raspberry Pi Imager.
- [ ] You have internet access

Select the following options in the Raspberry Pi Imager:
- [ ] Choose device: Raspberry Pi Zero (2)W 
- [ ] Choose OS: Raspberry Pi OS (other) → Raspberry Pi OS Lite (64-bit)
- [ ] Choose Storage: select your empty drive (for example: Drive (:E)) 

Now click next, you are now prompted if you would like to change the configuration. 
Change the following:
- [ ] Fill the login details to your liking
- [ ] Fill the network credentials for the network your computer is connected to.
- [ ] Enable SSH 

Now click on save and install the image. 

## 2. Setting up serial mode
The Pi Zero (2)w can work in different modes. For STEP, the serial mode was chosen. To set this up, we need to make some minor changes to files on the Micro-SD card we just flashed. More on the modes can be found [here](https://gist.github.com/gbaman/50b6cca61dd1c3f88f41).

Open up the drive in your file explorer and:
- [ ] In the config.txt, append the following:
```bash
dtoverlay=dwc2
enable_uart=1
```
- [ ] In the cmdline.txt, append the following **directly after rootwait:**
```bash
modules-load=dwc2,g_serial
```
- [ ] Make sure you saved and closed both files
- [ ] Now safely remove the drive and insert it into the Pi
- [ ]

# SSH with Pi

1.  Login to your router to see the Pi's IP address
2.  SSH into the pi: (or use putty)

```bash
ssh pi@<IP>
```

# Setting up the Pi

1.  update software

```bash
    sudo apt-get update
    sudo apt-get upgrade -> y
```

1.  install python3-venv:

```bash
sudo apt install python3-venv
sudo apt install python3-dev
```

# Connecting and pairing a new WBB

```bash
# Remove paired device
sudo bluetoothctl
paired-devices
remove <mac-adress>
exit
# pair new wbb
sudo bluetoothctl
scan on
-- click WBB sync button, note down the mac adress of the wbb.
pair <mac-adress>
trust <mac-adress>
connect <mac-adress>
scan off
exit
```

Device list:

| Title        | Title             |
| ------------ | ----------------- |
| pi zero 2w 1 |                   |
| WBB1         | 00:1F:C5:9E:F9:F5 |
| WBB2         | 00:22:4C:44:9E:A7 |
|              |                   |

# Cloning the repository

1.  install git

```bash
sudo apt-get install git
```

1.  navigate to users directory

```bash
cd ~
```

1.  clone repository

```bash
git clone https://github.com/TimoWalraven/STEP
```

1.  (optional) pull new changes

```bash
navigate to directory: cd STEP
git pull
```

# Setting up python

1.  Make virtual environment ( make sure you are in the users home directory)

```bash
cd ~
python3 -m venv STEPenv
```

1.  Activating venv on pi ssh:

```bash
source .virtualenvs/MNLEwii/bin/activate #Pi zero 2 W
source STEPenv/bin/activate #Pi zero W
```

1.  Updating pip and installing evdev

```bash
pip install --upgrade pip
pip install evdev
pip install pyserial
```

1.  deactivate venv

```bash
deactivate
```

# Setting up serial connection:

for pi zero 2 W:

```bash
sudo chmod 666 /dev/ttyGS0
```

For pi zero W: (Not working yet)

```bash
# sudo chmod 666 /dev/ttyS0
```

# Running the program from start:

Run the following command and paste this line at the end

\#OLD

```bash
sudo crontab -e
@reboot /home/pi/.virtualenvs/MNLEwii/bin/python /home/pi/MNLEwii/PI/step_pi_sender.py
```

\#NEW

```bash
sudo nano /etc/systemd/system/step.service

[Unit]
Description=step execution
After=multi-user.target

[Service]
Type=simple
ExecStart=/home/pi/STEPenv/bin/python /home/pi/STEP/PI/step_pi_sender.py
Restart=always
RestartSec=1

[Install]
WantedBy=multi-user.target

sudo systemctl daemon-reload
sudo systemctl enable step.service
sudo systemctl start step.service

sudo systemctl stop step.service
```

# run script from env shortcut

```bash
sudo /home/pi/.virtualenvs/MNLEwii/bin/python /home/pi/MNLEwii/PI/
sudo
```

