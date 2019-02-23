Keystickers' software is GUI driven; it's somewhat intuitive and self-explanatory; however, running the software does require the shell (command) prompt. See [README.md](https://github.com/Satoshiware/Keystickers/blob/master/README.md) for more details.\

## Mouse Entropy
After starting the program, the Mouse Entropy window opens simultaneously with the Main GUI. It will automatically close after sufficient mouse movements are collected. It is initially seeded from the java.security.SecureRandom RNG (Random Number Generator) class; the generated seed from all the mouse entropy is used by the org.jitsi.bccontrib.prng.FortunaGenerator RNG class.
![Mouse Entropy](https://user-images.githubusercontent.com/905743/53258423-d694b480-3689-11e9-91c7-d8c956905db6.png)

## Main GUI
**Number of Pages** is the total quantity of Keysticker sheets to be printed.\
**Select QC Destination** opens a dialog box to choose a directory where the QC Log will be generated.\
**Horizontal**, **Vertical**, and **Rotation** settings may be useful to counter any printer misalignment. Negative numbers will shift the printout in the opposite direction.\
**QR Foreground/Background Darkness** configures the greyscale for the private key QR codes. See this [Print Sample](https://github.com/Satoshiware/Keystickers/files/2895006/KS.Sample.pdf) for a better idea. This security feature, used properly, makes it more difficult for an attacker to read the QR code without first scratching off the holographic security sticker.\
The **Key Type** Dropdown and **Testnet** Checkbox configure the Private\Public Key.\
**RNG #1, #2, and #3** show available random-generator sources. Each Private Key is a mixture (XOR) from all three sources.\
**RNG Visual Check** Shows a window for each random-generator source. It's a quick validation that it's working.\
The **Keysticker Outline** and **Test Gray Scales** Checkboxes are useful setup features but they are not intended for production. The first box renders the Keysticker & scratch-off borders and the second box shows several "QR Foreground/Background Darkness" configurations on each printed sheet. This [Print Sample](https://github.com/Satoshiware/Keystickers/files/2895006/KS.Sample.pdf) shows both the outlines and QR darkness configurations.\
The **Print** button will generate the keys and the QC Log then it will open the print dialog box.\
The **Quality Control (QC)** button will open the QC Validation GUI.\
![Main GUI](https://user-images.githubusercontent.com/905743/53258424-d694b480-3689-11e9-8509-ce7396dea65c.png)

## External RNG (Random Number Generator) 
A third RNG source can be configured to help produce keys with even better entropy (mixed in with XOR). This external source can either be a file (with .dat extension) or a HWRNG (Hardware RNG). Many HWRNG will simply populate the /dev/random file. If such a device is running on the system, use the **Select Ext. RNG Source** button to configure the /dev/random data stream as the external RNG. Visit the [Hardware RNGs](https://github.com/Satoshiware/Keystickers/wiki/Hardware-RNGs) wiki for more information regarding HWRNGs and their configurations. After selecting an external RNG, if it is not a .dat file, it will automatically undergo baudrate testing. The results of this test are shown live at the terminal (command prompt).\
![Baudrate](https://user-images.githubusercontent.com/905743/53258421-d694b480-3689-11e9-9ea8-938ebf308840.png)

## RNG Validation
Click on the **RNG Visual Check** button to show windows for each Random Number Generator. This provides a quick way to verify each RNG source is working properly. Note: this does not demonstrate entropy (randomness) quality; it only shows that each one is operating as intended.\
![RNG Validation](https://user-images.githubusercontent.com/905743/53258429-d7c5e180-3689-11e9-8823-43d04bb4b945.png)

## QC Log
If the **QC Destination** is set, each time the **Print** button is pressed a **QC Log** is generated. This log contains validation codes for each Keysticker. A validation code consists of two truncated hashes in Base32; one for the Private Key and one for the Public Key (e.g. FN2T2 - JUHEM). This format prevents the information from being useful for anything other than simple QC validation. These codes provide a simple sanity check that there is no foul play in the setup and everything is working as expected (see **QC Validation** below). Also, information for each Random Number Generator (RNG) used to create the keys is included at the bottom of the log.\
![QC Log](https://user-images.githubusercontent.com/905743/53258422-d694b480-3689-11e9-8e6d-bfe37afa1d1d.png)

## QC Validation
Click the **Quality Control (QC)** button on the Main GUI to open the QC Validation tool. Either a Private Key or Public Key can be entered into the text box (press the "Enter" key when done). The first screen shot below shows the QC validation tool when it is first opened (or after blank data is entered).\
![QC Validation - Blank](https://user-images.githubusercontent.com/905743/53258425-d72d4b00-3689-11e9-9379-c6bdcba62bca.png)

After a Private Key is successfully entered, its validation code appears on the left.\
![QC Validation - Private Key](https://user-images.githubusercontent.com/905743/53258427-d72d4b00-3689-11e9-8a5b-0198f5e6c133.png)

When a Public Key is successfully processed, its validation code appears on the right.\
![QC Validation - Public Key](https://user-images.githubusercontent.com/905743/53258426-d72d4b00-3689-11e9-8b8c-cd62118ad386.png)

When a matching Public and Private Key are consecutively entered (order does not matter), the QC Validation tool changes color and indicates a "Valid Key Pair".\
![QC Validation - Success](https://user-images.githubusercontent.com/905743/53258428-d72d4b00-3689-11e9-8ea9-9fa674aac68f.png)