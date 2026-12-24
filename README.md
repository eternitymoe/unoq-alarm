# Arch Linux ARM for Arduino UNO Q

(Unofficial) Arch Linux ARM image for the Arduino UNO Q

## Build

On an aarch64 host running Debian trixie

Install dependencies

```bash
sudo apt update && sudo apt upgrade
sudo apt install ca-certificates coreutils wget dosfstools e2fsprogs findutils git gnupg gpgv libarchive-tools mount mtools python3 python3-venv rsync tar uidmap util-linux zstd
```

Clone the project and run

```bash
./build-unoq-alarm.sh
```

## Flash

**WARNING: Flashing will overwrite everything onboard**

Set the UNO Q to [EDL mode](https://docs.arduino.cc/software/app-lab/configure/flash/#step-1-set-your-board-to-edl-mode) and connect it to your computer

### Flash using qdl

Replace `image.tar.zst` with the actual filename

```bash
tar --zstd -xvf image.tar.zst
cd flash
sudo qdl --storage emmc prog_firehose_ddr.elf rawprogram0.xml patch0.xml
```

Remember to remove the jumper after flashing

## First boot

You need either a 1.8 V UART adapter OR a display and keyboard for initial setup

Default user / password: `alarm` / `alarm`

Use nmtui to connect to Wi-Fi

```bash
sudo nmtui
```

Once connected to the network, initialize new pacman keyring

```bash
sudo pacman-key --init
sudo pacman-key --populate archlinuxarm
```

Update the system

```bash
sudo pacman -Syu
```

Enable OpenSSH server

```bash
sudo systemctl enable --now sshd.service
```

Enable Bluetooth (if needed)

```bash
sudo systemctl enable --now bluetooth.service
```

## License

Build scripts are licensed under the [MIT License](LICENSE)

All other 3rd party software and firmware retain their respective licenses
