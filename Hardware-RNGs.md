The Keystickers' software has the ability to add a third entropy source intended for external HWRNGs. The first two entropy sources are Cryptographically Secure Pseudo RNGs. For all intents and purposes, this is more than sufficient; but, for the utmost piece of mind, pure entropy for each key generated may be desirable.

![HWRNGs](https://user-images.githubusercontent.com/905743/53106657-baa9db00-34f0-11e9-9a3d-e9079865e156.png)


Click on "Select Ext. RNG Source" to select the file that represents the HWRNG. The software accesses the HWRNG data stream as if it was a file. For non-Linux Operating Systems, this may be a problem. One solution is to dump the random data into an actual file and then read from that. In Linux/Unix, "Everything is a file" including hardware devices so reading directly from the hardware is possible.

![Select HWRNG](https://user-images.githubusercontent.com/905743/53107953-6a804800-34f3-11e9-8ec7-faa426dd5ec9.png)
***
Below are are several HWRNGs that were experimented with on the Raspberry Pi (using Raspbian).  to choose from. Here are some that have been experimented with here at Satoshiware and a few notes regarding each one.

## TrueRNG3
* 	**Website:** [ubld.it/truerng_v3](http://ubld.it/truerng_v3)
* 	**Install Guide:** [ubld.it/products/support/truerng-install-guide](http://ubld.it/products/support/truerng-install-guide)
* 	**RNG Source:** /dev/TrueRNG

## RPi HWRNG
* 	**Installation:**	sudo apt-get update
			sudo apt-get install -y  rng-tools
			sudo nano /etc/default/rng-tools
			add "HRNGDEVICE=/dev/hwrng" to the file rng-tools
			sudo service rng-tools restart
* 	**RNG Source:** 	/dev/random

## Chaos Key
* 	**Website:**	Altusmetrum.org/ChaosKey/
* 	**RNG Source:**	/dev/random
* 	**Notes:** 		After installation, this will automatically feed the entropy pool (/dev/random).
			The driver is available on most Linux kernels; however, it has been removed from Raspbian. 
			The source code, github.com/JulienVdG/raspki, is an example of a Raspbian kernel with
			Chaos Key support.

## BitBabbler
* 	**Website:**	bitbabbler.org/
* 	**Installation:**	sudo apt-get install bit-babbler
* 	**Configuration:**	/etc/bit-babbler/seedd.conf
* 	**Command:**	seedd -f 4 -b 65000 >> /home/pi/Desktop/random-bytes.dat	# This outputs bytes to a file.
* 	**RNG Source:**	/dev/random or /home/pi/Desktop/random-bytes.dat
* 	**Notes:**		After installation and configuration, BitBabbler (seedd) should run in the background and feed the OS entropy pool (/dev/random);
			however, if this doesn't work, use the seedd command to fill a .dat file with random data.
			The Keystickers' java program specially looks for the ".dat" extension to skip any baudrate testing.
			For whatever reason, the seedd command would crash if too many bytes were requested at one time. 
			This was overcome by using the append operator ">>" and then running the seedd command multiple times.
			If a .dat file is too small, it will be rejected by the Keystickers' java program.
			Files should only be used one time and then discarded!

## Araneus Alea II TRNG
* 	**Website:**	araneus.fi/products/alea2/en
* 	**Installation:**	sudo apt-get install libusb-dev
			Copy the Alea Linux files into its own directory
			At the terminal, move to the Alea directory and run "make"
* 	**Command:**	/.../AleaDirectory/randomfile -b 1000000 > random-byts.dat
* 	**RNG Source:**	/.../AleaDirectory/random-byts.dat
* 	**Notes:**		The Keystickers' java program specially looks for the ".dat" extension to skip any baudrate testing.
			If a .dat file is too small, it will be rejected by the Keystickers' java program.
			Files should only be used one time and then discarded!

## FST-01 (NeuG)
* 	**Website:**	gniibe.org/memo/development/gnuk/rng/neug.html
* 	**Purchase:** 	shop.fsf.org/storage-devices/neug-usb-true-random-number-generator
* 	**Installation:**	This device initially works as a regular USB memory stick. 
			Copy the USB contents to a new and safe location. 
			There is a file (INDEX.HTM) with instructions on how to change it into NeuG (RNG) mode.
* 	**Configuration:**	stty -F /dev/ttyACM0 -echo raw -parenb	
* 	**RNG Source:**	/dev/ttyACM0

## TRNG-N1
* 	**Website:**	electrodoodle.com/trng
* 	**Purchase:**	amazon.com/EDD-TRNG-N1-By-ElectroDoodle/dp/B07BRWVC5R
			ebay.com/itm/True-Random-Number-Generator-USB-2-0-By-ElectroDoodle-/173293195118
* 	**Configuration:**	stty -F /dev/ttyACM0 -echo raw -parenb	
* 	**RNG Source:**	/dev/ttyACM0

## OneRNG
* 	**Website:**	onerng.info
* 	**Purchase:**	moonbase.tictail.com/
* 	**Installation:**	stty raw -echo </dev/ttyACM0	# Put the tty device into raw mode (no echo, treat special like any other characters)
			echo cmd0 >/dev/ttyACM0		# Put the device into the avalanche/whitening mode
			echo cmdO >/dev/ttyACM0		# Turn on the feed to the USB
* 	**RNG Source:** 	/dev/ttyACM0

## Infinite Noise
* 	**Websites:**	[13-37.org/en/shop/infinite-noise-trng](https://13-37.org/en/shop/infinite-noise-trng)
			[https://github.com/13-37-org/infnoise](https://github.com/13-37-org/infnoise)
			[crowdsupply.com/13-37/infinite-noise-trng](https://crowdsupply.com/13-37/infinite-noise-trng)
* 	**Installation:**	Download and install the driver. See user manual for details.
			Plug Infinite Noise into the RPi computer; it will automatically start and it will auto feed
			/dev/random
* 	**RNG Source:** 	/dev/random

