# Virtual Machine
I do most of my Programming on my Desktop, 
for years it has been Arch Linux Manjaro,
you can use whatever Distro you want,
but I will only cover the Distors I need to work with,
and in this case, I am using AppVeyor and it uses Ubuntu,
therefore it will be the only VM I will be talking about.

I will talk about setting up a Virtual Machine using Kernel Virtual Machine or KVM [http://Linux-KVM.org](http://Linux-KVM.org),
I will only cover running it from a Linux Machine,
I have tried this from a Windows machine, 
and found that Windows runs better as a Virtual Machine or VM under KVM,
then the other way around,
most Windows users are not comfortable with running Linux,
but the whole point here is to run Ubuntu from a KVM,
and although we do not need a GUI since we will be doing everything from the Terminal,
I will set up Ubuntu Mate and install Cinnamon as the Desktop,
this is so that Windows users are not lost since this is as close to Windows as you will get.

My interest in this project, is to see if I can compile Windows applications on a Linux Machine,
so far I ran into a roadblock on Arch Linux Manjaro with failing dependencies,
so I have set up 3 versions of Ubuntu for testing in a KVM,
the last two LTS versions, and the latest version.

I will now cover my basic installation on Arch Linux Manjaro,
the reason I use it is simple, 
it is a rolling distribution that has bleeding-edge software packages.

Currently, I did not get this to install on Arch Linux Manjaro, 
due to a failure in mingw-w64-libthai which is required by mingw-w64-harfbuzz,
at some point, this will get fixed.

```bash
Arch Linux
sudo pacman --noconfirm --needed -S base base-devel multilib-devel cmake make pkg-config wget gperf;
sudo pacman --noconfirm --needed -S icu harfbuzz harfbuzz-icu mesa lib32-mesa;
sudo pacman --noconfirm --needed -S gcc autoconf automake make cmake ruby perl glibc lib32-glibc libc++;
sudo pacman --noconfirm --needed -S autoconf bison flex autogen git texinfo bash zlib;
sudo pacman --noconfirm --needed -S net-tools inetutils git lib32-openssl openssl clang lib32-clang llvm;
sudo pacman --noconfirm --needed -S ninja python patch scons sed shellcheck libtiff zlib gd graphicsmagick;
sudo pacman --noconfirm --needed -S gcc autoconf automake net-tools inetutils doxygen gettext libtool;
sudo pacman --noconfirm --needed -S yasm fontconfig freetype2 lib32-fontconfig lib32-freetype2;
sudo pacman --noconfirm --needed -S xorg-fonts-type1 p7zip unzip zip lzip bzip2;
sudo pacman --noconfirm --needed -S mingw-w64-binutils mingw-w64-crt mingw-w64-gcc mingw-w64-headers; 
sudo pacman --noconfirm --needed -S mingw-w64-winpthreads autoconf-archive libdatrie;
sudo pacman --noconfirm --needed -S base-devel mono mono-tools xterm wine-staging playonlinux winetricks;
sudo pacman --noconfirm --needed -S wine-gecko wine-mono zenity unixodbc wine-nine;
yay --noconfirm --needed -S mingw-w64-libdatrie mingw-w64-configure mingw-w64-bzip2 mingw-w64-zlib;
yay --noconfirm --needed -S fail2ban rsync cppcheck tidy npm;
sudo winetricks --self-update;
yay --noconfirm --needed -S q4wine dxvk-bin mono-basic wineasio wine-installer wine-browser-installer;
yay --noconfirm --needed -S wine-libusb-git wine-mono-gecko-version-fix;
regsvr32 wineasio.dll;
wine64 regsvr32 wineasio.dll;

# if one fails they all fail due to dependencies
yay --noconfirm --needed -S mingw-w64-libthai;
yay --noconfirm --needed -S mingw-w64-fontconfig;
yay --noconfirm --needed -S mingw-w64-harfbuzz;
yay --noconfirm --needed -S mingw-w64-freetype2;
yay --noconfirm --needed -S mingw-w64-qt5-base
yay --noconfirm --needed -S mingw-w64-boost;

```

# virsh
For development with VM, I would rather have it all on a separate hard drive, this makes it easier to manage,
if you take a hard drive and format it for ex4, and then mount it at runtime like this:

```bash
sudo pacman --noconfirm -R playonlinux;
sudo pacman --noconfirm -R gnu-netcat; 
sudo pacman --noconfirm --needed -S openbsd-netcat;
sudo pacman --noconfirm --needed -S playonlinux;
sudo pacman --needed -S ebtables;
# fail2ban iproute2 systemd ufw
sudo pacman --noconfirm --needed -S dhclient dnsmasq dmidecode bridge-utils vde2 libguestfs spice-protocol packagekit kexec-tools fmt;
sudo pacman --noconfirm --needed -S qemu qemu-arch-extra qemu-block-gluster qemu-block-iscsi qemu-block-rbd qemu-guest-agent; 
sudo pacman --noconfirm --needed -S libvirt virt-viewer virt-manager virt-install extra/edk2-ovmf;
sudo pacman --noconfirm --needed -S vagrant spice-vdagent xf86-video-qxl edk2-armvirt libvirt-python libvirt-storage-rbd;
sudo pacman --noconfirm --needed -S libvirt-dbus libvirt-storage-gluster cockpit cockpit-machines;
yay --noconfirm --needed -S vagrant-libvirt virt-backup virtio-win qt-virt-manager;
yay --noconfirm --needed -S spice-guest-tools-windows;

```

Now we need to modify grub:

```bash
# Edit line 
# GRUB_CMDLINE_LINUX_DEFAULT=quiet
# to ensure intel_iommu=on is in it
# GRUB_CMDLINE_LINUX_DEFAULT=quiet intel_iommu=on
sudo gedit /etc/default/grub;
sudo grub-mkconfig -o /boot/grub/grub.cfg;
# Reboot to take effect
```

supermin:

```bash
if ! sudo libguestfs-test-tool; then 
    if cd "${TheWorkSpace}"; then
        git clone https://github.com/jeonsi/arch_supermin_patch.git;
        if cd "${TheWorkSpace}arch_supermin_patch"; then
            sudo pacman --noconfirm -Syu patch pkg-config;
            makepkg -si;
        fi
        if ! sudo libguestfs-test-tool; then echo "Failed libguestfs-test-tool"; fi
    fi
fi


```

libvirt configuration file:

```bash
mkdir -p ~/.config/libvirt;
if [ -f /etc/libvirt/libvirt.conf ]; then
    if [ ! -f ~/.config/libvirt/libvirt.conf ]; then
        sudo cp -rv /etc/libvirt/libvirt.conf ~/.config/libvirt/ && sudo chown "${USER}":"${USER}" ~/.config/libvirt/libvirt.conf;
    fi
else
    echo "Failed /etc/libvirt/libvirt.conf";
fi

```

The best way to store Virtual Machine Cow files is on a separate hard drive,
this is not so easy using the GUI, so I will not use it, instead, I will use the Command line:

```bash
UUID=ef60681c-e11d-4f8b-9707-571a18b8354a /media/KvmStorage ext4 defaults,noatime 0 2

```

You will have to modify the setting for the ram, size, and for "vcpus", giving it under half your threads, 
I make a folder called Linux to hold all my Linux iso files, 
then run this command to create a VM, and the command below it to start and pull up the viewer.

```bash
virt-install --name Ubuntu-Mate-Cinnamon-Hirsute-21_04 --ram 12048 --disk path=/media/KvmStorage/Cows/images/Ubuntu-Mate-Cinnamon-Hirsute-21_04.qcow2,size=125 --vcpus 9 --os-type linux --os-variant generic --console pty,target_type=serial --cdrom /media/KvmStorage/Linux/ubuntu-mate-21.04-Hirsute-desktop-amd64.iso

virsh start Ubuntu-Mate-Cinnamon-Hirsute-21_04 && virt-viewer -w Ubuntu-Mate-Cinnamon-Hirsute-21_04
```

# Ubuntu
For testing Ubuntu, I used Mate, then upgraded it to Cinnamon, using KVM on Arch Linux Manjaro.

* New Hirsute Hippo 20.10 [https://ubuntu-mate.org/download/amd64/hirsute/](https://ubuntu-mate.org/download/amd64/hirsute/)
* LTS Focal Fossa   20.04 [https://ubuntu-mate.org/download/amd64/focal/](https://ubuntu-mate.org/download/amd64/focal/)
* LTS Bionic Beaver 18.04 [https://releases.ubuntu-mate.org/bionic/](https://releases.ubuntu-mate.org/bionic/)

```bash
# Add Cinnamon, and remember to change to it on login, the icon to the upper right.

sudo apt install -y cinnamon-desktop-environment lightdm

# Ubuntu KVM Guest

sudo apt install -y qemu-guest-agent spice-vdagent

```

Ubuntu has a repository for this, but this would be too much to install on AppVeyor, although I have not tried it,
it seems to take a long time to install, around 1843 packages, and of this date,
this only works in 20.04, and might be that way till the next LTS comes out,
so use an LTS and do not upgrade the OS till you know you can,
and it fails on 20.04, I will test it on 18.04.

```bash
# Note: I have seen "bash: - : invalid option" on Ubuntu 20.04, but it still runs the commands, run the below.
if [ ! -f ~/.bash_aliases ]; then touch ~/.bash_aliases; fi; 
echo "alias python=python2;" >> ~/.bash_aliases; alias python=python3;
if [ -f /usr/bin/python2 ]; then sudo ln -s /usr/bin/python2 /usr/bin/python; fi
or
if [ ! -f ~/.bash_aliases ]; then touch ~/.bash_aliases; fi; 
echo "alias python=python3;" >> ~/.bash_aliases; alias python=python3;
if [ -f /usr/bin/python3 ]; then sudo ln -s /usr/bin/python3 /usr/bin/python; fi

# FIXME
sudo apt-get install -y qt5-default

sudo apt-get install -y software-properties-common lsb-release build-essential libfontconfig1;
sudo apt-get install -y mesa-common-dev libglu1-mesa-dev checkinstall check wine;

# 20 and above
sudo apt-get install -y wine;
# 18 and below
sudo apt-get install -y wine-stable;

# python 2
sudo apt-get install -y python-dev;
# python 3
sudo apt-get install -y python3 python-dev python3-dev;
sudo apt-get install -y libxml2-dev libxslt1-dev zlib1g-dev python-pip xz-utils libgdk-pixbuf2.0-0;
sudo apt-get install -y autoconf automake autopoint bash bison bzip2 flex gcc g++ gettext gperf;
sudo apt-get install -y openssl git binutils cmake make intltool libtool lzip libtool-bin;
sudo apt-get install -y p7zip-full patch perl ruby unzip wget cmake-doc ninja-build libx32gcc-7-dev;
sudo apt-get install -y libffi-dev libltdl-dev libssl-dev libxml-parser-perl pkg-config scons sed; 
sudo apt-get install -y g++-multilib libc6-dev-i386 clang fail2ban rsync cppcheck tidy npm;
sudo apt-get install -y g++-7-multilib g++-multilib gcc-7-multilib gcc-multilib lib32asan4;
sudo apt-get install -y lib32atomic1 lib32cilkrts5 lib32gcc-7-dev lib32gcc1 lib32stdc++6 lib32ubsan0;
sudo apt-get install -y lib32gomp1 lib32itm1 lib32mpx2 lib32quadmath0 lib32stdc++-7-dev libx32cilkrts5; 
sudo apt-get install -y libc6-dev-i386 libc6-dev-x32 libc6-i386 libc6-x32 libx32asan4 libx32atomic1;  
sudo apt-get install -y libx32gomp1 libx32itm1 libx32quadmath0 libx32stdc++-7-dev libx32stdc++6 libx32ubsan0;

```

Fail2ban should be on all Linux distributions.

```bash
if [ ! -f /etc/fail2ban/jail.local ]; then
    sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local;
    echo "bantime = 3666h\n maxretry = 3\nignoreip = 127.0.0.1/8" | sudo tee -a "/etc/fail2ban/jail.local" > /dev/null;
fi
sudo systemctl start fail2ban || sudo systemctl restart fail2ban;
sudo systemctl status fail2ban;
sudo systemctl enable fail2ban;
```
