I like to build Ubuntu and Fedora packages inside chroots so that I don't have to pollute my main installation with a bunch of development packages.

## Ubuntu

```
$ export CHROOT_BASE="$HOME/chroot/mantic"
$ sudo debootstrap --variant=buildd --arch=amd64 mantic $CHROOT_BASE http://us.archive.ubuntu.com/ubuntu/
$ sudo cp /etc/apt/sources.list $CHROOT_BASE/etc/apt
$ sudo mount -t proc proc $CHROOT_BASE/proc
$ sudo mount -t sysfs sysfs $CHROOT_BASE/sys

```

## Fedora

Since we don't have the keys to the repository yet, we'll disable gpg signing by creating a `dnf.conf`:

```
$ export CHROOT_BASE="$HOME/chroot/39"
$ sudo mkdir -p $CHROOT_BASE/etc/dnf
$ cat << EOF | sudo tee $CHROOT_BASE/etc/dnf/dnf.conf
[main]
gpgcheck=False
installonly_limit=3
clean_requirements_on_remove=True
best=False
skip_if_unavailable=True
EOF
$ sudo chown -r root:root $CHROOT_BASE
```
Now we can initialize the base system:

```
$ sudo dnf install \
    --installroot=$CHROOT_BASE \
    --releasever=39 \
    --setopt=install_weak_deps=False \
    --setopt=keepcache=True \
    --assumeyes \
    --nodocs \
    systemd dnf glibc-langpack-en passwd rtkit policycoreutils \
    NetworkManager audit firewalld selinux-policy-targeted kbd zchunk sudo \
    vim-minimal systemd-udev rootfiles less iputils deltarpm sqlite lz4
```

Now we can restore the correct `dnf.conf`:

```
$ sudo cp $CHROOT_BASE/etc/dnf/dnf.conf.rpmnew $CHROOT_BASE/etc/dnf/dnf.conf
```