# m0xnu — Galaxy Note 2 (GT-N7100 / t0) port (UNTESTED)

This archive holds only the Note 2 pieces of the port. The shared files (mkxnu.py, xnushim, patches) still contain the Galaxy S3 code: it is the build base of the port and cannot be removed without breaking the build. `patches/u-boot-midas-xnu.patch` is the shared base patch (chainload, xnufb, LPM); `patches/u-boot-t0-xnu.patch` adds the Note 2 support on top of it.

Not tested on a real Galaxy Note 2. iOS 6.1.6 is not ported. No `.py` installer.

## 8. Galaxy Note 2 (`GT-N7100` / t0) — **UNTESTED**

> **Warning**: Nothing in this section was tested on a real Galaxy Note 2. The U-Boot stage, `tools/mkxnu.py` target selection and the `xnushim` drivers exist. Touch uses a new Melfas MMS152 path. Display (FIMD0), Wi-Fi (BCM4334 on SDHCI3) and touch keys (Cypress @ 0x20) use the same hardware blocks, pins and addresses as on the S3 (checked in the t0 kernel), so the S3 shim code applies unchanged. Audio, sensors, camera and the iOS 6.1.6 root filesystem are **not** ported. Back up your partitions first (Section 1).

### 8.1 Build the Note 2 U-Boot (`out/chain.itb`)
```bash
git clone https://github.com/fourkbomb/u-boot.git u-boot
git -C u-boot checkout d78ae52c24500808f16cd9ec788cf4b42af41300
git -C u-boot apply ../patches/u-boot-midas-xnu.patch
git -C u-boot apply ../patches/u-boot-t0-xnu.patch
TAG=standalone bash tools/build-chain.sh
```
The patch adds the Note 2 (t0) board path: panel rails (LDO13 1.8 V, LDO25 3.0 V), reset (GPF2[1]), OLED_ID strap (GPF1[0]: low = EA8061, high = S6EVR02), panel timings, and the S6EVR02 / EA8061 DSI drivers.

At run time `xnufb` reads the panel ID over DSI and prints the variant it uses, for example:
```
xnufb: Note 2 (t0) board, panel s6evr02 (OLED_ID 1)
t0_amoled: s6evr02 ID 10 xx xx, UB variant
```
S6EVR02: `ID[1] == 0x10` selects UB (YOUM), else standard. EA8061: `ID[1] == 0x13` selects M4, else SM2. On SM2, `ID[2]` selects the slew sequence (0..3, else rev 04). If the read fails, the driver uses standard / SM2 and prints the error. **UNTESTED**.

### 8.2 Build the Note 2 XNU FIT Image (UNTESTED)
`mkxnu.py` takes per-device settings with `--device n7100` (dot-pitch 267 PPI). The Note 2 PIT is not in the repo, so give the partition start LBAs from your own PIT dump:
```bash
heimdall print-pit --no-reboot > pit.txt   # in Download Mode
python3 tools/mkxnu.py --device n7100 --pit pit.txt \
  --emmc-root --emmc-var --fb --disp --gpu \
  --args "cpus=4 serial=3 cs_enforcement_disable=1 amfi_get_out_of_my_way=1" \
  -o out/xnu-n7100.itb
```
`--pit` reads the `SYSTEM` / `USERDATA` start blocks from the `heimdall print-pit` text. Without a PIT, pass `--system-lba N` / `--userdata-lba N`. `mkxnu.py` stops if a needed LBA is missing. The `CACHE` read limit (`0xb000` sectors) is the same as on the S3.

This build was run in the project workspace with the iPhone4,1 iOS 9.3.5 firmware from `tools/fw.py`: the S3 image (`out/xnu.itb`) and the Note 2 image (`out/xnu-n7100.itb`, built with a sample PIT) both complete. **The sample PIT numbers are not real Note 2 values: always rebuild with your own `pit.txt`.** **UNTESTED on hardware**: not run on a Note 2. With `--device n7100`:
- Touch: Melfas MMS152 (I2C3 @ 0x48, INT GPM2[3]); record size from the OLED_ID strap (GPF1[0] low = EA8061 / Magna, 8-byte; high = S6EVR02 / LSI, 6-byte). S3 MMS114 path unchanged.
- Display: FIMD0 backend, same block and 720x1280 mode; panel bring-up comes from the Note 2 U-Boot (`xnufb`).
- Wi-Fi: BCM4334 on SDHCI3 (0x12540000), WLAN_EN GPJ0[0], SDIO GPK3[0..6], same clock gates.
- Touch keys: Cypress at 0x20 on GPL0[1:2], INT GPJ0[3], 2-key layout (Menu/Back).
- GPU: Mali-400 MP4, same as the S3. `gpu.c` had an uninitialized read (`ent.is_gpp`) that broke the `-Werror` build with GCC 13; fixed by copying the queue entry through a `uint32_t` union view.

### 8.3 Flash the Note 2 U-Boot (UNTESTED)
1. Enter Samsung Download Mode on the GT-N7100 (**Volume Down + Home + Power**).
2. Flash a non-chainload `fourkbomb/u-boot` build to `BOOT` (or `RECOVERY`) with Heimdall / Odin. This gives a working `fastboot` (recovery escape hatch).
3. Boot into `fastboot` and check `fastboot devices`.
4. Flash only the chainloader:
   ```bash
   fastboot flash boot out/chain.itb
   fastboot reboot
   ```
5. On serial console, check the `xnufb` lines (board, panel name, OLED_ID and panel ID). Expect the Note 2 panel to light up only if the ID read and variant choice are correct; this is unverified.
   - Hold **Volume Down** during boot to enter `fastboot` again and reflash.
   - Hold **Power + Volume Down for 8 s** to force-reset an unresponsive device.

> **Not done for the Note 2**: `xnushim` drivers for Note 2-only hardware (audio, sensors, camera), and an iOS 6.1.6 kernel/root filesystem port. Section 5 (`out/xnu.itb`) and the `.py` installer do not support the Note 2.
