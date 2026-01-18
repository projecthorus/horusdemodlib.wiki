Last Updated: 2026-01-18

**IMPORTANT: horusdemodlib v0.6.0 has now been released. Please refer to the [main wiki page](https://github.com/projecthorus/horusdemodlib/wiki) for links to setup guides. The below information is for historical reference only.**

This page provides information on how you can get involved in testing out the Horus Binary v3 ('Horus v3') mode.

## Aims of Horus Binary v3
Horus v3 was developed with the aim of making the transmitted packet format more flexible and (for the most part) _self-describing_.

Some key points about this new format:
* [ASN.1](https://en.wikipedia.org/wiki/ASN.1) is used for binary packing. Our [schema is here](https://github.com/projecthorus/horusdemodlib/blob/horusv3dev/horusbinaryv3/HorusBinaryV3.asn1). This results in a packet that can be of variable length. If you want to see how telemetry data gets packed into bits, you can experiment using [this tool](https://xssfox.github.io/horusbinaryv3/). 
* Frame sizes (before forward error correction) can be either 32, 48, 64, 96, or 128 bytes to accomodate the variable-size ASN.1 encoded packet. We expect that the 48 and 64 byte frame sizes will be the most common, with 48 bytes sufficient to transmit similar data to a Horus v2 packet. 
* Payload IDs are replaced with a free-form callsign field - no more payload ID requests!
* Custom fields can be added to the packet without the need for a separate custom field list. Some caveats apply, and we'll be providing guidance on how to optimally use the custom field capability.
* The underlying 4FSK modem is (mostly) unchanged. Some modifications were required to handle the multiple packet lengths. We are still using Golay(23,12) FEC. **The decoder is backwards compatible with Horus v1 and v2.**

## How to Receive (while Horus v3 is in beta)
We currently have Horus v3 implemented in the following:

### Cross-Platform - WebHorus-Dev
* WebHorus (Development Version) - [https://horus-dev.sondehub.org/](https://horus-dev.sondehub.org/)

### Windows / OSX - Horus-GUI
* Horus-GUI v0.5.0-beta
  * If you have a Github account, [go here](https://github.com/projecthorus/horus-gui/actions) and pick the latest workflow run with 0.5.0 in the name, and scroll to the bottom of the page to download the binary for your system. Note that we only support OSX 13 or newer.
  * If you don't have a Github account, the Windows binary is [available here.](https://www.dropbox.com/scl/fi/mcubl72wcqzdgrgaj5a4m/horus-gui_v0.5.0-beta_WIN64.zip?rlkey=mewe5s7t4rr6c9pai4jy6f6di&dl=0)

### Linux
We have an updated version of the horusdemodlib python library available in TestPyPi. Installing this isn't too difficult, though make sure you have at least Python 3.9 available on your system. If you're running an older version of Raspbian/Debian which has Python 3.8 or older, then it's time to update! We've tested horusdemodlib on Debian/Raspbian Trixie, Bullseye and Bookworm.

Make sure you have the following packages installed:
```
git python3-pip python3-venv python3-dev python3-cffi libffi-dev
```

If you have an existing horusdemodlib installation running, we recommend that you remove the horus_demod binary that may have been installed as part of this, to avoid conflicts with the new software structure:
```
sudo rm /usr/local/bin/horus_demod
```
(Or... it might be a good time to re-image to a newer version of Debian/Raspbian)

Clone this repository (while we'll be installing horusdemodlib from PyPi, we need some scripts and configuration files from here):
```
$ git clone https://github.com/projecthorus/horusdemodlib/
$ cd horusdemodlib
$ git checkout horusv3dev
```

Create a virtual environment and then enter it by running:
```
$ python3 -m venv venv
$ . venv/bin/activate
```

Now install the testing version of this library by running:
```
DON'T DO THIS ANYMORE - Use the main install guides. Left here for future reference only.
$ pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ horusdemodlib
```

Note that there is no more needed to compile the C parts of the decoder! These are all included in the python package.

If you end up with error messages along the lines of `ERROR: Could not build wheels for cffi which use PEP 517 and cannot be installed directly` then it means we may not be producing python wheels for your platform. You should be able to allow python to build the package automatically during install by installing some additional packages with: `sudo apt-get install python3-cffi libffi-dev`
You should then be able to re-run the installation command above. It may take some time to build the package.

From here you can follow the rest of the instructions in the [existing setup guide](https://github.com/projecthorus/horusdemodlib/wiki/1.2--Raspberry-Pi-'Headless'-RX-Guide#3-configuration-file-changes). Make sure you use the startup scripts from the directory you just git clone'd!

When you test out the startup script, you can verify you're running the latest version by looking for a line with:
```
INFO: horusdemodlib v0.5.x - horus_demod
```
If you *don't* see this, then it's possible it's using an older version of horus_demod from a previous install.

### Updating the testing version
To update to the most recent testing version, you would run:
```
$ pip install -U --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ horusdemodlib
```

## How to Transmit
Currently the following firmware supports Horus V3:
* For Vaisala RS41 radiosondes - RS41-NFW: https://github.com/Nevvman18/rs41-nfw
* For Meteomodem M20 radiosondes: Developmental code in this branch https://github.com/sq2ips/m20-custom-firmware/tree/horus-v3


