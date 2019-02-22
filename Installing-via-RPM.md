Currently we build and support RPMs for the following distros:
 * Centos 6 and 7
 * RHEL 6 and 7
 * Fedora N and N-1, where N is most recent stable release of Fedora

### Centos / RHEL 7 users

    sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    sudo wget https://bintray.com/wand/general-rpm/rpm -O /etc/yum.repos.d/bintray-wanduow-general-rpm.repo

### Centos / RHEL 6 users

    sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm
    sudo wget https://bintray.com/wand/general-rpm/rpm -O /etc/yum.repos.d/bintray-wanduow-general-rpm.repo

### Fedora users

    sudo wget https://bintray.com/wand/general-rpm/rpm -O /etc/yum.repos.d/bintray-wanduow-general-rpm.repo