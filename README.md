# ASUS Laptop With QCNFA765 (WCN6855) Linux WiFi Fix

This project provides a workaround for ASUS laptops equipped with the Qualcomm QCNFA765 (WCN6855) WiFi chipset, which functions correctly on Windows 10/11 but fails to load properly on Linux.

> **🚨 Important Notice: 5 GHz works well, 2.4 GHz does not, and 6 GHz has not been tested**


## ⚠️ Disclaimer

This method is **experimental** and provided as a **proof of concept** only.

> [!CAUTION]
> * The modification merely forces the Linux kernel to load the driver. *
> * WiFi performance, stability, and security have **not** been validated.
> * Modifying firmware files involves risk. **Always back up original files first.**
> * The author assumes **no responsibility** for hardware damage or data loss resulting from the use of this guide 

## Background

Certain ASUS laptops ship with a vendor-specific variant of the Qualcomm QCNFA765 chipset.  
While Windows drivers fully support this hardware, Linux kernels (tested up to 6.1+) fail to recognize it due to missing board definitions in the ath11k firmware.

### Symptoms

- `dmesg` reports failure to load `board-2.bin`
- Error indicates that a matching board ID cannot be found

The configuration ID requested by Linux:

```
bus=pci,vendor=17cb,device=1103,subsystem-vendor=105b,subsystem-device=e103,
qmi-chip-id=18,qmi-board-id=255
```

## Root Cause Analysis

Analysis of the Windows driver (`QcWlan.DeviceDesc.685x`) confirms that  
`SUBSYS_E103105B` is an ASUS-specific configuration.

However, this ID is **absent** from the Linux ath11k firmware database (`board-2.bin`), causing the driver load failure.

## Solution Overview

By modifying `board-2.bin`, we map the missing ASUS-specific ID (`e103`)  
to an existing, compatible configuration (`e105 / board-id 268`).

This effectively **tricks the driver** into loading successfully.

### Mapping Details

- **Source (Actual Device)**
  - `subsystem-device = e103` (ASUS laptop)

- **Target (Borrowed Configuration)**
  - `subsystem-device = e105` (QC_Hamoa_IOT_EVK)
  - `qmi-board-id = 268`

## Prerequisites

- Linux system (tested on Fedora Kinoite; other distributions should work similarly)
- ath11k firmware installed (`/lib/firmware/ath11k/...`)
- Python environment
- Tool: `qca-swiss-army-knife`

## Step-by-Step Instructions

### 1. Obtain the Tool

```bash
git clone https://github.com/qca/qca-swiss-army-knife.git
cd qca-swiss-army-knife
```

### 2. Backup and Extract Firmware

Locate `board-2.bin` (path may vary):

```bash
/lib/firmware/ath11k/WCN6855/hw2.0/board-2.bin
```

Backup and copy to your working directory:

```bash
cp /lib/firmware/ath11k/WCN6855/hw2.0/board-2.bin .
cp board-2.bin board-2.bin.bak
```

Extract the firmware contents:

```bash
./tools/scripts/ath11k/ath11k-bdencoder -e board-2.bin
```

This produces multiple `.bin` files and a `board-2.json` file.

### 3. Modify `board-2.json`

Append the following entry to the end of the `board` array:

```json
{
  "name": [
    "bus=pci,vendor=17cb,device=1103,subsystem-vendor=105b,subsystem-device=e103,qmi-chip-id=18,qmi-board-id=255"
  ],
  "data": "bus=pci,vendor=17cb,device=1103,subsystem-vendor=105b,subsystem-device=e105,qmi-chip-id=18,qmi-board-id=268.bin"
}
```

⚠️ Ensure valid JSON syntax (add a comma after the previous object if required).

### 4. Rebuild Firmware

```bash
./tools/scripts/ath11k/ath11k-bdencoder -c board-2.json
```

### 5. Install and Reboot

```bash
sudo cp board-2.bin /lib/firmware/ath11k/WCN6855/hw2.0/board-2.bin
reboot
```

## Verification

After reboot, confirm successful firmware loading:

```bash
dmesg | grep ath11k
```

The WiFi device should now initialize correctly.

---

**Project Status:** Experimental / Maintenance Mode  
No further updates planned.
