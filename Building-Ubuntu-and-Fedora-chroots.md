I like to build Ubuntu and Fedora packages inside chroots so that I don't have to pollute my main installation with a bunch of development packages.

## Ubuntu

```
$ sudo debootstrap --variant=buildd --arch=amd64 mantic /home/dholm/chroot/mantic http://us.archive.ubuntu.com/ubuntu/
$ sudo cp /etc/apt/sources.list /home/dholm/chroot/mantic/etc/apt
$ sudo mount -t proc proc /home/dholm/chroot/mantic/proc
$ sudo mount -t sysfs sysfs /home/dholm/chroot/mantic/sys

```

## Fedora

(coming soon)