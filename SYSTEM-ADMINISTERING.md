# **🛠️ Windows Boot Repair System Administrater.**

# *Fixing Corrupted Bootloaders & Rebuilding UEFI Boot Partitions**
Is your Windows machine failing to boot with errors like "Boot Device Not Found", "Invalid Partition Table", or a black screen of death? I specialize in diagnosing and repairing:

-Corrupted Bootloaders *(bootrec /fixboot, bootrec /rebuildbcd)....**

-UEFI Boot Partition Reconstruction *(bcdboot, diskpart)....**

-MBR/GPT Conversion & Recovery....

-Windows Recovery Environment *(WinRE)* Repairs....

## SEE HOW I FIXED A UEFI Bootloader ISSUES IN JUST LESS THAN 10 MINUTES!!!

First if you encounter issue like this: A blue screen of death.
<img width="1359" height="1006" alt="image" src="https://github.com/user-attachments/assets/dd331c61-082e-4227-ad9b-6daabb93f202" />


# **Preparing for Repair: Creating a Windows Install USB**

First, I accessed Windows recovery tools when the recovery partition is inaccessible, a Windows install USB is required. 

Within the tool, I accept the user agreement, selected the option to "Create installation media", chose "USB flash drive", and followed the prompts to complete the process.

<img width="1749" height="507" alt="image" src="https://github.com/user-attachments/assets/9a6af69d-7841-43b6-8b89-0249c0af256d" />


I backed up the user BCD (Boot Configuration Data) file by using Command Prompt.
<img width="1452" height="617" alt="image" src="https://github.com/user-attachments/assets/37fb6f73-bbb4-4709-873d-3a94c5b0c778" />

<img width="1459" height="514" alt="image" src="https://github.com/user-attachments/assets/add2edb9-505c-49cd-b005-630e3425f278" />


*Inside Command Prompt, I used DiskPart to assign a drive letter to the UEFI partition, which typically lacks one*

Typed diskpart, then list disk to identify Windows installation disk (usually a GPT partition)....
Selected the disk using sel disk [disk_number] (e.g., sel disk 0)....
Typed list vol to find the UEFI partition, which is usually around 100MB, formatted as FAT32, and has no drive letter....
Selected this volume using sel vol [volume_number] (e.g., sel vol 1) and assign it a letter with assign letter=[anyletter] (e.g., assign letter=T)....
Typed exit to leave DiskPart...
Navigated to the assigned UEFI drive (e.g., T:) and confirmed the presence of EFI, Microsoft, and Boot directories....
Formatted the UEFI partition by typing format [UEFI_drive_letter]: /FS:FAT32 (e.g., format T: /FS:FAT32) and confirm the data destruction....
Verify the location of your Windows installation folder (typically C:\Windows) before proceeding....
Rebuilded the UEFI partition using the BCDboot command: BCDboot [Windows_drive_letter]:\Windows /s [UEFI_drive_letter]: /f UEFI (e.g., BCDboot C:\Windows /s V: /f UEFI)....
Closed Command Prompt and turn off the PC; upon reboot, the system booted into Windows after all these configurations....
After rebuilding, I verified the presence of the EFI folder and the BCD file on the UEFI drive....

<img width="1353" height="1017" alt="image" src="https://github.com/user-attachments/assets/d9b345f6-9e97-4fc2-927f-4743e661f6e5" />


**Here is a flowchart illustrating the steps to repair a broken UEFI bootloader:**
<img width="669" height="934" alt="image" src="https://github.com/user-attachments/assets/2f3a8899-d22d-4b06-8fc3-12e7eb398397" />
<img width="500" height="935" alt="image" src="https://github.com/user-attachments/assets/e847e967-1930-4b45-a133-6c65959bb8a8" />


**Here is a timeline summarizing the Windows UEFI Bootloader Repair Workflow:**

<img width="781" height="905" alt="image" src="https://github.com/user-attachments/assets/693cf0cc-839f-47f4-acba-a2892aecadc3" />
<img width="777" height="931" alt="image" src="https://github.com/user-attachments/assets/624438b1-dc8f-4c3e-8dd1-5c65f1ecccd9" />

A New PC is NOW Rebuilt!!! 

A User can now do their work efficiently!!! 

<img width="695" height="870" alt="image" src="https://github.com/user-attachments/assets/935e3d93-d94c-4c76-a76a-5eae6c897e6d" />


# **Post-Fix Considerations**
Rebuilding the UEFI partition generates a basic BCD file which enables booting but may lose access to the Windows recovery console. Upgrading using the original USB can restore the recovery partition, though it creates a second one, which is fixable but optional. Additionally, if dual-booting, you'll need to modify the BCD file to include other operating systems, but fixing a corrupted bootloader is often simpler than reinstalling Windows.