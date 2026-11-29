MACOS MONTEREY FOR SURFACE GO 2 PENTIUM Y4425!!!!

using open core I have managed to get macOS Monterey 12.7.6
running smooth on the Microsoft surface go 2 (pentium)

IMPORTANT NOTE:

upon first boot you may get a critical error warning
in which follow the guide below:

Steps for installation:

1. unzip both files and move the unzipped AirportItlwm.kext
to the path  {SurfaceGo2-Monterey > USB > EFI > OC > Kexts}

2. make a macOS installer usb by downloading macOS Monterey
from Mac App Store or using terminal and running the create
install media command.

3. mount the usb efi folder and copy the efi folder from
the USB folder in the SurfaceGo2-Monterey folder we made earlier

4. once usb is ready run these commands in order to get
successful boot (replace 2s1 with whatever your usb identifier for efi is)
sudo diskutil mount disk2s1
plutil -replace Misc.Security.SecureBootModel -string Disabled /Volumes/EFI/EFI/OC/config.plist
plutil -extract Misc.Security.SecureBootModel raw /Volumes/EFI/EFI/OC/config.plist (this should print disabled)

Now eject the usb and install!
