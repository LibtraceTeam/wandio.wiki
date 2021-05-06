Currently we build and support RPMs for the following distros:
 * Centos 6 and 7
 * RHEL 6 and 7
 * Fedora N and N-1, where N is most recent stable release of Fedora

### Centos / RHEL 7 users

First, install the EPEL package repositories for your distribution:

    sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm


Now you can install the libwandio packages:

    curl -1sLf 'https://dl.cloudsmith.io/public/wand/libwandio/cfg/setup/bash.rpm.sh' | sudo -E bash
    
    sudo yum install libwandio1 libwandio1-devel wandio1-tools

### Centos / RHEL 8 users

First, install the EPEL package repositories for your distribution:

    sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm



Now you can install the libwandio packages:

    curl -1sLf 'https://dl.cloudsmith.io/public/wand/libwandio/cfg/setup/bash.rpm.sh' | sudo -E bash

    sudo yum install libwandio1 libwandio1-devel wandio1-tools

### Fedora users

This is straightforward, just run the following:

    curl -1sLf 'https://dl.cloudsmith.io/public/wand/libwandio/cfg/setup/bash.rpm.sh' | sudo -E bash

    sudo dnf install libwandio1 libwandio1-devel wandio1-tools