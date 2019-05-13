Currently we build and support RPMs for the following distros:
 * Centos 6 and 7
 * RHEL 6 and 7
 * Fedora N and N-1, where N is most recent stable release of Fedora

### Centos / RHEL 7 users

First, install the EPEL package repositories for your distribution:

    sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

Then, create a file in `/etc/yum.repos.d/bintray-wanduow-general-rpm.repo` and paste in the following:

    #bintray-wand-general-rpm - packages by wand from Bintray
    [bintray-wand-general-rpm]
    name=bintray-wand-general-rpm
    baseurl=https://dl.bintray.com/wand/general-rpm/centos/$releasever/$basearch/
    gpgkey=https://bintray.com/user/downloadSubjectPublicKey?username=wand
    gpgcheck=0
    repo_gpgcheck=1
    enabled=1

Now you can install the libwandio packages:

    sudo yum install libwandio1 libwandio1-devel wandio1-tools

### Centos / RHEL 6 users

First, install the EPEL package repositories for your distribution:

    sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm

Then, create a file in `/etc/yum.repos.d/bintray-wanduow-general-rpm.repo` and paste in the following:

    #bintray-wand-general-rpm - packages by wand from Bintray
    [bintray-wand-general-rpm]
    name=bintray-wand-general-rpm
    baseurl=https://dl.bintray.com/wand/general-rpm/centos/$releasever/$basearch/
    gpgkey=https://bintray.com/user/downloadSubjectPublicKey?username=wand
    gpgcheck=0
    repo_gpgcheck=1
    enabled=1

Now you can install the libwandio packages:

    sudo yum install libwandio1 libwandio1-devel wandio1-tools

### Fedora users

Create a file in `/etc/yum.repos.d/bintray-wanduow-general-rpm.repo` and paste in the following:

    #bintray-wand-general-rpm - packages by wand from Bintray
    [bintray-wand-general-rpm]
    name=bintray-wand-general-rpm
    baseurl=https://dl.bintray.com/wand/general-rpm/fedora/$releasever/$basearch/
    gpgkey=https://bintray.com/user/downloadSubjectPublicKey?username=wand
    gpgcheck=0
    repo_gpgcheck=1
    enabled=1

Now you can install the libwandio packages:

    sudo dnf install libwandio1 libwandio1-devel wandio1-tools