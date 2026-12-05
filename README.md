<img width="1920" height="1080" alt="Screenshot 2026-12-05 at 11 52 30" src="https://github.com/user-attachments/assets/cef2dde3-a64d-479f-8bd6-891fc8d1237e" />

# tahoe-efi-t480s
My EFI for a T480s that runs macOS 26.7.3 Tahoe.

<img width="1920" height="1080" alt="Screenshot 2026-12-05 at 11 52 48" src="https://github.com/user-attachments/assets/68f5daf2-b754-482f-aee0-266e4916764d" />

What doesn't work:
AirDrop, Handoff, Universal Clipboard (everything that requires a Broadcom wifi card basically)

Specifications:
Model : Lenovo ThinkPad T480s
Storage : Intel 7600p
CPU : Intel i7-8650U
Graphices : Intel UHD Graphics 620
SMBIOS : MacBookPro16,1
WI-FI card: Intel Dual Band Wireless-AC 8265
OpenCore version : 1.0.8 DEBUG

Decompress the file first and rename "EFI-2" to "EFI".
Make sure to open ProperTree, open the config.plist, go to Root > PlatformInfo > Generic and replace all of the values that say "REPLACE" with the values in the OpenCore guide, specifically here : https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/kaby-lake.html#platforminfo

<img width="1920" height="1080" alt="Screenshot 2026-12-05 at 11 52 30" src="https://github.com/user-attachments/assets/cef2dde3-a64d-479f-8bd6-891fc8d1237e" />
