# Laptop Hardware Maintenance and SSD Upgrade

## Project Overview

I upgraded my MSI GF63 Thin 10SC laptop from a 256GB Western Digital NVMe SSD to a 1TB PNY CS2340 NVMe SSD. This hands-on project demonstrates hardware identification, laptop disassembly, disk cloning, component replacement, troubleshooting and Windows boot verification. The additional storage supports gaming, applications and IT home labs using Oracle VirtualBox.

## System Specifications

| Component | Specification |
|---|---|
| Laptop | MSI GF63 Thin 10SC |
| Processor | Intel Core i5-10500H |
| Memory | 8GB DDR4 |
| Operating system | Windows 11 Home |
| Original SSD | Western Digital PC SN530 256GB |
| Replacement SSD | PNY CS2340 1TB PCIe Gen4 NVMe, M.2 2280 |
| Cloning software | Acronis True Image OEM |

## Tools and Equipment

- Precision Phillips screwdriver and plastic pry tool
- PNY 1TB SSD upgrade kit and USB transfer adapter
- Acronis True Image OEM
- Windows Disk Management and File Explorer

## Upgrade Procedure

### Step 1: Original laptop hardware

Identified the original Western Digital SSD, RAM, battery, cooling assembly and additional storage bay.

![Original laptop hardware](01-original-hardware.jpg)

### Step 2: Replacement SSD and adapter

Selected the PNY CS2340 1TB M.2 NVMe SSD and USB transfer adapter.

![Replacement SSD and adapter](02-upgrade-kit.jpg)

### Step 3: Connect replacement SSD

Connected the new SSD using the included USB transfer adapter. The new drive was initially not detected; disk detection was checked before proceeding.

![Connect replacement SSD](03-usb-adapter.jpg)

### Step 4: Open Acronis True Image OEM

Opened Acronis and used the Clone Disk utility to migrate the existing Windows installation.

![Open Acronis True Image OEM](04-acronis.jpg)

### Step 5: Select source disk

Selected the original 256GB Western Digital SSD as the source.

![Select source disk](05-source-disk.jpg)

### Step 6: Select destination disk

Selected the new PNY SSD as the destination. Verified the disk selections before proceeding.

![Select destination disk](06-destination-disk.jpg)

### Step 7: Select migration method

Selected the option to replace the disk in the same computer.

![Select migration method](07-migration-method.jpg)

### Step 8: Review cloning summary

Reviewed the proposed GPT partition layout and expanded Windows C: partition of approximately 932GB.

![Review cloning summary](08-cloning-summary.jpg)

### Step 9: Clone the disk

Allowed Acronis to copy and merge partitions without interrupting the operation.

![Clone the disk](09-cloning-progress.jpg)

### Step 10: Confirm successful cloning

Acronis reported that the disk was successfully cloned.

![Confirm successful cloning](10-cloning-success.jpg)

### Step 11: Disconnect power

Shut down Windows, unplugged the charger, opened the laptop and identified the internal battery connector.

![Disconnect power](11-battery-connector.jpg)

### Step 12: Remove internal battery

Disconnected and removed the internal battery before working on the SSD.

![Remove internal battery](12-battery-removed.jpg)

### Step 13: Remove original SSD

Removed the M.2 retaining screw and carefully extracted the original SSD.

![Remove original SSD](13-original-ssd-removed.jpg)

### Step 14: Compare both SSDs

Compared the original Western Digital 256GB drive with the new PNY 1TB drive.

![Compare both SSDs](14-ssd-comparison.jpg)

### Step 15: Inspect original thermal pads

Inspected the original thermal pads and reused them during installation.

![Inspect original thermal pads](15-thermal-pads.jpg)

### Step 16: Install replacement SSD

Inserted the cloned PNY SSD into the M.2 slot and secured it with the retaining screw.

![Install replacement SSD](16-new-ssd-installed.jpg)

### Step 17: Reconnect battery and reassemble

Reinstalled and reconnected the battery, then reattached the bottom cover.

![Reconnect battery and reassemble](17-battery-reconnected.jpg)

### Step 18: Verify Windows and storage

Booted into the existing Windows 11 installation and verified 932GB total C: capacity with 729GB free in File Explorer.

![Verify Windows and storage](18-storage-verification.jpg)

## Troubleshooting

| Issue | Action / outcome |
|---|---|
| Replacement SSD initially not detected | Checked disk detection before cloning; the destination was subsequently available in Acronis. |
| Laptop did not initially power on after reassembly | Connected the AC adapter and successfully booted Windows. Battery-only startup was not independently verified. |

## Results

| Metric | Before | After |
|---|---:|---:|
| SSD capacity | 256GB | 1TB |
| Windows C: capacity | 217GB | 932GB |
| Free space after upgrade | — | 729GB |
| Windows reinstallation | — | Not required |

## Skills Demonstrated

- Laptop hardware disassembly and reassembly
- Hardware identification and compatibility assessment
- M.2 NVMe SSD replacement
- Internal battery disconnection and reconnection
- USB storage troubleshooting
- Disk cloning and operating system migration
- GPT partition layout review and storage expansion
- Windows boot and storage verification
- Technical documentation

## Conclusion

The SSD upgrade and Windows migration were successful. The laptop now has substantially more storage for applications, games and virtual machines. The original SSD was retained as a fallback. Individual application and virtual machine functionality should be verified separately.

