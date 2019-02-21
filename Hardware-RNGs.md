The Keystickers' software has the ability to add a third entropy source intended for external HWRNGs. The first two entropy sources are Cryptographically Secure Pseudo RNGs. For all intents and purposes, this is more than sufficient; but, for the utmost piece of mind, pure entropy for each key generated may be desirable.

![HWRNGs](https://user-images.githubusercontent.com/905743/53106657-baa9db00-34f0-11e9-9a3d-e9079865e156.png)


Click on "Select Ext. RNG Source" to select the file that represents the HWRNG. The software accesses the HWRNG data stream as if it was a file. For non-Linux Operating Systems, this may be a problem. One solution is to dump the random data into an actual file and then read from that. In Linux/Unix, "Everything is a file" including hardware devices so reading directly from the hardware is possible.

SOME ONLY WORK ON LINUX!! no exception. Made to feed the entropy pool /dev/random

**Notes:** The Keystickers' java program specially looks for the ".dat" extension to skip any baudrate testing. If a .dat file is too small, it will be rejected by the Keystickers' java program. Files should only be used one time and then discarded!

**Notes:** After installation and configuration, BitBabbler (seedd) should run in the background and feed the OS entropy pool (/dev/random); however, if this doesn't work, use the seedd command to fill a .dat file with random data. The Keystickers' java program specially looks for the ".dat" extension to skip any baudrate testing. For whatever reason, the seedd command would crash if too many bytes were requested at one time. This was overcome by using the append operator ">>" and then running the seedd command multiple times. If a .dat file is too small, it will be rejected by the Keystickers' java program. Files should only be used one time and then discarded!

* **RNG Source:** /dev/random or /home/pi/Desktop/random-bytes.dat Some devices can't be read directly even in linux and will have to dump to a file first.

![Select HWRNG](https://user-images.githubusercontent.com/905743/53107953-6a804800-34f3-11e9-8ec7-faa426dd5ec9.png)
***
Below are are several HWRNGs that were experimented with on the Raspberry Pi (using Raspbian).  to choose from. Here are some that have been experimented with here at Satoshiware and a few notes regarding each one.

## TrueRNG3
* **Website:** [ubld.it/truerng_v3](http://ubld.it/truerng_v3)
* **Install Guide:** [ubld.it/products/support/truerng-install-guide](http://ubld.it/products/support/truerng-install-guide)
* **RNG Source:** /dev/TrueRNG

## Raspberry Pi HWRNG
* **Installation:**<pre><code>sudo apt-get update\
sudo apt-get install -y rng-tools\
sudo nano /etc/default/rng-tools\
\# add "HRNGDEVICE=/dev/hwrng" to the file rng-tools\
sudo service rng-tools restart
* **RNG Source:** /dev/hwrng

## Chaos Key
* **Website:** [Altusmetrum.org/ChaosKey](http://www.Altusmetrum.org/ChaosKey)
* **Notes:** After installation, this will automatically feed the entropy pool (/dev/random).\
The driver is available on most Linux kernels; however, it has been removed from Raspbian.
* **RNG Source:** /dev/random

## BitBabbler
* **Website:** [bitbabbler.org](http://www.bitbabbler.org)
* **Installation:** <pre><code>sudo apt-get install bit-babbler</code></pre>
* **Configuration File:** /etc/bit-babbler/seedd.conf
* **RNG Source:** /dev/random
* **Create Entropy File:** <pre><code>\# Run the following command multiple times.\
                            \# Each execution will append 65 KB to the file random-bytes.dat\
                            seedd -f 4 -b 65000 >> random-bytes.dat  # Output bytes to a file.</code></pre>

## Araneus Alea II TRNG
* **Website:** [araneus.fi/products/alea2/en](https://www.araneus.fi/products/alea2/en)
* **Installation:** <pre><code>sudo apt-get install libusb-dev\
		    \# Copy the Alea Linux files into their own directory\
		    \# From the new Alea directory, run the "make" command\
                    /.../AleaDirectory/make</code></pre>
* **Create Entropy File:** <pre><code>\# Execute "randomfile" multiple times from the Alea directory\
                           \# Each execution will append 1 MB to the file random-bytes.dat\
                           /.../AleaDirectory/randomfile -b 1000000 >> random-byts.dat</code></pre>

## FST-01 (NeuG)
* **Website:** [gniibe.org/memo/development/gnuk/rng/neug.html](https://www.gniibe.org/memo/development/gnuk/rng/neug.html)
* **Purchase:** [shop.fsf.org/storage-devices/neug-usb-true-random-number-generator](https://shop.fsf.org/storage-devices/neug-usb-true-random-number-generator)
* **Configuration:** <pre><code>stty -F /dev/ttyACM0 -echo raw -parenb</code></pre>
* **RNG Source:** /dev/ttyACM0

## TRNG-N1
* **Website:**	[electrodoodle.com](http://www.electrodoodle.com)
* **Configuration:** <pre><code>stty -F /dev/ttyACM0 -echo raw -parenb</code></pre>
* **RNG Source:** /dev/ttyACM0

## OneRNG
* **Website:** [onerng.info](http://www.onerng.info)
* **Purchase:** [moonbase.tictail.com](https://moonbase.tictail.com)
* **Configuration:** <pre><code>stty raw -echo </dev/ttyACM0  # Put the tty device into raw mode\
                               echo cmd0 >/dev/ttyACM0       # Put the device into the avalanche/whitening mode\
                               echo cmdO >/dev/ttyACM0       # Turn on the feed to the USB</code></pre>
* **RNG Source:** /dev/ttyACM0

## Infinite Noise
* **Website:** [crowdsupply.com/13-37/infinite-noise-trng](https://crowdsupply.com/13-37/infinite-noise-trng)
* **Purchase:** [13-37.org/en/shop/infinite-noise-trng](https://13-37.org/en/shop/infinite-noise-trng)
* **GitHub:** [https://github.com/13-37-org/infnoise](https://github.com/13-37-org/infnoise)
* **RNG Source:** /dev/random

