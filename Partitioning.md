Based on @CanonKong's notes.

## Method 1
For a 64-bit system with an MBR-formatted single hard drive and a single partition:

1. Install the system in Legacy Boot Mode.
2. In the system's root directory (of the partition), create an EFI/BOOT folder.
3. Rename csmwrapx64.efi to bootx64.efi and place it in the EFI/BOOT folder.

## Method 2
For a 64-bit system with an MBR-formatted single hard drive and a single partition:

1. Install the system in Legacy Boot Mode.
2. In the system's root directory (of the partition), create an EFI/BOOT folder.
3. Rename efishell to bootx64.efi and place it in the EFI/BOOT folder.
4. Copy csmwrapx64.efi to the same folder.
5. Create a startup.nsh script to launch csmwrapx64.efi or other EFI files. Ensure csmwrapx64.efi is the last entry in the script.

## Method 3
For a 64-bit system with an MBR-formatted single hard drive and multiple partitions:

1. Install the system in Legacy Boot Mode.
2. In the root directory of any partition, create an EFI/BOOT folder.
3. Rename csmwrapx64.efi to bootx64.efi and place it in the EFI/BOOT folder.

## Method 4
For a 64-bit system with an MBR-formatted single hard drive and multiple partitions:

1. Install the system in Legacy Boot Mode.
2. In the root directory of any partition, create an EFI/BOOT folder.
3. Rename efishell to bootx64.efi and place it in the EFI/BOOT folder.
4. Copy csmwrapx64.efi to the same folder.
5. Create a startup.nsh script to launch csmwrapx64.efi or other EFI files. Ensure csmwrapx64.efi is the last entry in the script.

## Method 5
For a 64-bit system with an MBR-formatted multiple hard drives and partitions:

1. Prioritize the first hard drive (set as default by the motherboard) and install the system in Legacy Boot Mode.
2. In the root directory of any partition, create an EFI/BOOT folder.
3. Rename csmwrapx64.efi to bootx64.efi and place it in the EFI/BOOT folder.

## Method 6
For a 64-bit system with an MBR-formatted multiple hard drives and partitions:

1. Prioritize the first hard drive (set as default by the motherboard) and install the system in Legacy Boot Mode.
2. In the root directory of any partition, create an EFI/BOOT folder.
3. Rename efishell to bootx64.efi and place it in the EFI/BOOT folder.
4. Copy csmwrapx64.efi to the same folder.
5. Create a startup.nsh script to launch csmwrapx64.efi or other EFI files. Ensure csmwrapx64.efi is the last entry in the script.

## Method 7
For a FAT16/32-formatted USB drive:

1. Create an EFI/BOOT folder in the root directory.
2. Rename csmwrapx64.efi to bootx64.efi and place it in the EFI/BOOT folder.
3. Set the USB drive as the first boot device.
4. Press ESC during startup to interrupt automatic booting and select the desired hard drive.

## Method 8
For a FAT16/32-formatted USB drive:

1. Create an EFI/BOOT folder in the root directory.
2. Rename efishell to bootx64.efi and place it in the EFI/BOOT folder.
3. Copy csmwrapx64.efi to the same folder.
4. Create a startup.nsh script to launch csmwrapx64.efi or other EFI files. Ensure csmwrapx64.efi is the last entry in the script.
5. Set the USB drive as the first boot device.
6. Press ESC during startup to interrupt automatic booting and select the desired hard drive.

# Notes:
BIOS Setting: Security Boot and Fast Boot must be disabled.
MBR Requirement: All methods require the disk to use MBR partitioning.
WIN7 system above: Need to delete the original hole EFI folder before you create an EFI/BOOT folder.
File Handling: csmwrapx64.efi must be the final entry in startup.nsh to ensure proper boot order.
USB Configuration: For USB-based installations, ensure the drive is formatted correctly and prioritized in BIOS.