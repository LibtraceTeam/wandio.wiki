We now do our own packaging of libwandio for Debian and Ubuntu. Packages are built and uploaded to our repository automatically as part of the release process. This means that you can be sure that you are always running the latest libwandio code (assuming your system is running a "supported" Debian or Ubuntu release).

We will always aim to provide libwandio packages for both current Debian and Ubuntu releases, as well as any LTS releases that have not yet reached EOL.

As of June 2026, libwandio packages are now hosted at https://packages.nz -- previously they were hosted at Cloudsmith. While we will continue to publish new packages on Cloudsmith, we strongly recommend switching over to using the packages.nz repository where possible.

## How to install the libwandio packages

Simply run the following commands to add the WAND repository to your sources list and install the libwandio packages:

    sudo apt-get install -y curl apt-transport-https ssl-cert ca-certificates gnupg lsb-release

    sudo rm -f /etc/apt/sources.list.d/wand-*.list         # only required if you're switching over from Cloudsmith, new users can skip this step

    DISTRO_CODENAME=$(lsb_release -sc)
    curl -fsSL https://packages.nz/repository-public-key.asc | sudo gpg --dearmor -o /etc/apt/keyrings/packages-nz.gpg
    echo "deb [signed-by=/etc/apt/keyrings/packages-nz.gpg] https://libtrace.packages.nz/debian ${DISTRO_CODENAME} main" | sudo tee /etc/apt/sources.list.d/libtrace-packages-nz.list
    sudo apt update

    sudo apt-get install libwandio1-dev wandio1-tools

## Notes

For Debian Jessie, we had to backport a more recent version of the liblz4 packages than what is available in the official Debian repos. This upgraded package will be automatically installed from our repository along with the libwandio packages. In theory, the newer version of the package should be backwards compatible and not cause any problems with software that relied on the standard version, but we cannot offer any guarantees. If in doubt, Jessie users may prefer to compile and install libwandio from source instead.