# How-to-reset-the-BIOS-on-HP-Laptop-15-dw3004nl-on-Linux

Manual for **HP Laptop 15-dw3004nl** running Linux (Fedora / UEFI distributions).

## Device Technical Sheet

| Parameter | Value |
| :--- | :--- |
| **Notebook Model** | HP Laptop 15-dw3004nl (15-dw3000 Series) |
| **Product ID (ProdID)** | `304K5EA#ABZ` |
| **System Board ID** | `881E` (shared ROM image: `0881D.bin`) |
| **SoftPaq Package** | `sp155621.exe` (BIOS F.68 Rev.A) |
| **Current ROM Version** | `F.71` (rollback blocked by HP) |


---

## 1. Why this happens and how to fix it

**Why this happens:** On HP laptops of this series, BIOS version **F.71** has stability issues on Linux and prevents downgrading via the standard installer. Additionally, when you wipe Windows to install Linux, you delete the internal `HP_TOOLS` partition containing the pre-boot support files (`HP` and `Hewlett-Packard`).

**How to fix it:** By copying the official `HP` and `Hewlett-Packard` folders into `/boot/efi/EFI/` on the internal SSD, the motherboard reads the support files directly from the disk and boots normally every time without needing a USB stick plugged in—even if HP blocks the ROM downgrade.

---

## 2. How to unlock the PC (Black screen or stuck on F10)

If the screen remains black on boot or gets stuck before loading the OS, follow these steps:

> [!WARNING]
> **Important:** On this model and BIOS version, **DO NOT** use the `Windows + B` key combination to recover the BIOS from a flash drive, as it forces the laptop into a blue error screen (*"The BIOS recovery files cannot be found"*). Follow the steps below instead.

1. **Force shut down the PC:** Hold the power button for 10–15 seconds until the power LED turns off completely.
2. **Unplug all cables:** Disconnect the power adapter, Ethernet cable, and any USB devices.
3. **Hard reset:** Hold the power button for 30 seconds to drain residual power (this does not delete any data).
4. **Download the HP BIOS recovery tool:** For this model (`HP Laptop 15-dw3004nl`), download the official HP SoftPaq package (`sp155621.exe`) from HP's FTP server:
   `https://ftp.hp.com/pub/softpaq/sp155501-156000/sp155621.exe`
   > [!IMPORTANT]
   > You need a working **Windows PC** and a **USB flash drive** (4 GB to 32 GB) for steps 5 and 6.
5. **Format the USB stick (MBR + FAT32):**
   > [!CAUTION]
   > **THIS ERASES ALL FILES ON THE USB STICK. PROCEED WITH CAUTION.**
   
   Open **Command Prompt (CMD) as Administrator** on Windows, type `diskpart`, and run the following commands:
   ```text
   list disk
   ```
   > [!NOTE]
   > Replace `X` with the disk number of your USB stick from the list above.
   ```text
   select disk X
   clean
   convert mbr
   create partition primary
   format fs=fat32 quick label="HP_TOOLS"
   assign
   exit
   ```
6. **Create the recovery drive:** Run `sp155621.exe` on Windows, accept the license, select **"Create Recovery USB flash drive"**, and choose your `HP_TOOLS` USB stick.
7. **Boot with the USB stick plugged in:** Insert the USB stick into the right-side USB port of the HP laptop, reconnect the charger, and press the power button once normally. The laptop should now boot into Linux.

---

## 3. Restore the support files on the internal SSD

Once you reach your Linux desktop using the USB stick, copy the support folders onto the internal SSD so you can boot without the USB stick:

```bash
sudo cp -rf /run/media/\$USER/HP_TOOLS/HP /boot/efi/EFI/
sudo cp -rf /run/media/\$USER/HP_TOOLS/Hewlett-Packard /boot/efi/EFI/
sync
```

After running these commands, **shut down your PC** (DO NOT reboot), unplug the USB stick, and power it back on. The laptop should now boot normally on its own.

---

## 4. Rules to prevent the BIOS from bricking again

* **Block automatic firmware updates (`fwupd`):** Prevents GNOME Software, KDE Discover, or Fedora from attempting BIOS updates on reboot:
  ```bash
  sudo systemctl stop fwupd.service
  sudo systemctl mask fwupd.service fwupd-refresh.timer
  ```
* **Update the system via terminal:** On Fedora, use `sudo dnf upgrade --refresh` (and `flatpak update`) instead of offline GUI updates.
* **NEVER format `/boot/efi`:** If you reinstall Linux or switch distros, use manual partitioning and mount the existing EFI partition without formatting it.
* **Keep the `HP_TOOLS` USB stick safe:** Store it in a drawer without formatting it in case you ever replace the SSD.

---

I used AI assistance and community posts to figure out these steps and revive my PC.
**Feel free to star this repo!**

