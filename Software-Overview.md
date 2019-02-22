Keystickers' software is GUI driven; it's somewhat intuitive and self-explanatory; however, running the software does require the shell (command) prompt. See [README.md](https://github.com/Satoshiware/Keystickers/blob/master/README.md) for more details.\

## Mouse Entropy
After starting the program, the Mouse Entropy window opens simultaneously with the Main GUI. It will automatically close after sufficient mouse movements are collected. It is initially seeded from the java.security.SecureRandom RNG (Random Number Generator) class; the generated seed from all the mouse entropy is used by the org.jitsi.bccontrib.prng.FortunaGenerator RNG class.
![Mouse Entropy](https://user-images.githubusercontent.com/905743/53258423-d694b480-3689-11e9-91c7-d8c956905db6.png)

## Main GUI
**Number of Pages** is the total quantity of keysticker sheets to be printed.\
**Select QC Destination** opens a dialog box to choose a directory where the QC Log will be generated.\
**Horizontal**, **Vertical**, and **Rotation** settings may be useful to counter any printer misalignment. Negative numbers will shift the printout in the opposite direction.\
**QR Foreground/Background Darkness** configures the greyscale for the private key QR codes. See this [Print Sample](https://github.com/Satoshiware/Keystickers/files/2895006/KS.Sample.pdf) for a better idea. This security feature, used properly, makes it more difficult for an attacker to read the QR code without first scratching off the holographic security sticker.\
The **Key Type** Dropdown and **Testnet** Checkbox configure the Private\Public Key.\
**RNG #1, #2, and #3** show available random-generator sources. Each Private Key is a mixture (XOR) from all three sources.\
**RNG Visual Check** Shows a window for each random-generator source. It's a quick validation that it's working.\
The **Keysticker Outline** and **Test Gray Scales** Checkboxes are useful setup features but they are not intended for production. The first box renders the keysticker & scratch-off borders and the second box shows several "QR Foreground/Background Darkness" configurations on each printed sheet. This [Print Sample](https://github.com/Satoshiware/Keystickers/files/2895006/KS.Sample.pdf) shows both the outlines and QR darkness configurations.\
The **Print** button will generate the keys and the QC Log then it will open the print dialog box.\
The **Quality Control (QC)** button will open the QC Validation GUI.\
![Main GUI](https://user-images.githubusercontent.com/905743/53258424-d694b480-3689-11e9-8509-ce7396dea65c.png)

## QC Log
![QC Log](https://user-images.githubusercontent.com/905743/53258422-d694b480-3689-11e9-8e6d-bfe37afa1d1d.png)

## External RNG
Most devices populate the well known /dev/random and the data stream can pull from that.
Ext RNG Source. Prints data to the command line. What other features do the same?
![Baudrate](https://user-images.githubusercontent.com/905743/53258421-d694b480-3689-11e9-9ea8-938ebf308840.png)

## RNG Validation
![RNG Validation](https://user-images.githubusercontent.com/905743/53258429-d7c5e180-3689-11e9-8823-43d04bb4b945.png)

## QC Validation
![QC Validation - Blank](https://user-images.githubusercontent.com/905743/53258425-d72d4b00-3689-11e9-9379-c6bdcba62bca.png)
![QC Validation - Public Key](https://user-images.githubusercontent.com/905743/53258426-d72d4b00-3689-11e9-8b8c-cd62118ad386.png)
![QC Validation - Private Key](https://user-images.githubusercontent.com/905743/53258427-d72d4b00-3689-11e9-8a5b-0198f5e6c133.png)
![QC Validation - Success](https://user-images.githubusercontent.com/905743/53258428-d72d4b00-3689-11e9-8ea9-9fa674aac68f.png)