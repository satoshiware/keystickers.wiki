A secure setup with well planned policies and procedures is absolutely essential for success. Here are some considerations that may help ensure flawless security.

# Hardware
If there are wireless features (WIFI, Bluetooth, etc.) in your setup, disabled them; hardware that cannot reliably turn off wireless connectivity should not be used. Best practice, if possible, is to only use hardware that doesn't have any wireless components (including mouse & keyboard). Oh, and don't forget, disconnect that wired LAN!

## Requirements
    • Dedicated Computer Isolated from the Internet/LAN (e.g. Raspberry Pi 3 B+)
    • Wired Printer without Wireless Features (e.g. HP LaserJet Pro M402n)
    • Wired QR Code Scanner (e.g. Kercan KR-230-EIO)

## Risks
The hardware tools used to manufacture your Keystickers may hold onto sensitive key information even after powering them down. For a better grasp on the situation, both the printer and QR scanner, here at Satoshiware, were dismantled and audited. See pictures below:

![Printer Circuitry](https://user-images.githubusercontent.com/905743/52658798-24a2fe80-2eb9-11e9-8a7b-4528162ff85c.png)
![Main Printer PCB](https://user-images.githubusercontent.com/905743/52658801-266cc200-2eb9-11e9-8a96-583f8c596ebc.png)

The first Picture is the HP LaserJet Pro M402n printer with the side panel removed. Two power PCBs and the main control PCB (upper left) are shown. The second picture is a close up of the main control PCB. There are 3 critical ICs shown: 256 MB Micron Nand Flash, 128 KB EtronTech DRAM, and proprietary processor by HP.

![Code Scanner](https://user-images.githubusercontent.com/905743/52658808-2a004900-2eb9-11e9-82d7-b88f7a1dadf0.png)

Shown above is the control circuity for the Kercan KR-230-EIO QR code scanner: it contains a Newtologic embedded controller (made specifically for scanning barcodes) and an 8 MB Winbond serial Flash.
The documentation for both these products give no indication that processed information is stored in their flash memories. The probability is low and there's no good engineering motivation to do so; however, because it is possible with the ICs shown, it is something to consider.
If your goal is to influence and empower thousands in your area, it may be good insurance to mass produce several hundred Keysticker sheets and then destroy and replace your hardware.

# Operating System
The operating system used for the Keysticker software has bearing on the overall security of the wallets created. Always use a clean install with an open source, simple, and well-known OS. The OS must support basic GUI features. The more minimalist the setup the better. Whatever OS you use, make sure it is download from a reputable source and verify the checksum.

# Fail to Plan then Plan to Fail
Just a few more steps and the setup is ready to make Bitcoin wallets: install and configure the printer, isolate the computer (e.g. disable wireless), and load the Keysticker software. However, there's one last critical ingredient to ensure success: a detailed plan regarding setup, manufacturing, and security. Once the print jobs are complete and quality control exercised, the entire setup becomes a liability. Have a plan in place that, if followed, will ensure all keys are securely manufactured and then obliterated when done; a plan that outlines potential risks and how to mitigate them. The preparation of a detailed plan cannot be stressed enough. Designing a plan helps discover potential pitfalls and it also exercises the mind on what practices or risks are unacceptable. Strictly following the plan will free the mind from possible anxiety and fear later on.