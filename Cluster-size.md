For SD card recording continuous multichannel RAW audio on OpenWrt, format with a 128 KiB (or 256 KiB) cluster size and ensure the partition is properly aligned to the SD card's erase block boundary.
Multichannel 32-bit / 48 kHz audio generates a steady, predictable stream of sequential writes (roughly 192 KB/s per channel, or ~3 MB/s for 16 channels). Because this is real-time audio, minimizing write latency spikes from the SD card's internal controller is far more critical than maximizing peak throughput.

Why 128 KiB – 256 KiB is Optimal Here

* SD Card Flash Architecture: Modern 256 GB SDXC cards use internal NAND flash erase blocks (Allocation Units) typically sized at 4 MiB or 8 MiB. Using a 128 KiB or 256 KiB cluster divides evenly into these hardware blocks, preventing partial-block read-modify-write cycles that cause audio buffer dropouts.
* OpenWrt CPU/RAM Efficiency: Embedded routers running OpenWrt have limited CPU and RAM. Larger clusters reduce the size of the File Allocation Table (FAT), meaning the kernel spends less CPU time looking up or allocating new clusters during continuous recording.
* Why not go bigger (e.g., 4 MiB)? Larger clusters can cause occasional micro-stutters when the kernel flushes dirty pages to a slower SD card bus, whereas 128 KiB–256 KiB keeps write chunks smooth and predictable.

## Crucial OpenWrt Setup Steps

To prevent audio dropouts and filesystem corruption on OpenWrt:

### 1. Align the Partition to 4 MiB

Before formatting, make sure your partition starts on an exact 4 MiB (or 8 MiB) boundary so clusters don't straddle two physical flash blocks:

```
# Example using parted on OpenWrt (replace /dev/sda with your SD reader device)
parted -s /dev/sda mklabel gpt
parted -s /dev/sda mkpart primary 4MiB 100%
```
### 2. Format with exfatprogs on OpenWrt

Install the exfat-mkfs and kmod-fs-exfat packages in OpenWrt, then format with 128 KiB or 256 KiB clusters:

```
opkg update
opkg install kmod-fs-exfat exfat-mkfs

# Format with 256 KiB clusters (ideal for multichannel streams)
mkfs.exfat -c 256K -L AUDIO_REC /dev/sda1
```

### 3. Mount Options to Prevent Dropouts

When mounting the card in OpenWrt (via /etc/config/fstab or CLI), use noatime and discard (TRIM) to keep write latency low:

```
mount -t exfat -o noatime,discard /dev/sda1 /mnt/sdcard
```

* noatime: Stops the router from writing metadata timestamps back to the SD card every time a file is accessed.
* discard: Allows the SD card controller to clear deleted blocks in the background, preventing sudden write-speed drops when the card gets full.

_Tip: Because exFAT has no journaling, a sudden power loss on your router can corrupt the active recording. If possible, power the OpenWrt device via a small USB UPS/power bank, or close/rotate WAV/RAW files every 15–30 minutes in your recording script._
