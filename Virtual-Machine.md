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

# Operating System (OS)
What OS you use is up to you,
but to ensure we are set up the same,
I must show you what needs to be installed,
and currently, this will only cover Arch Linux Manjaro,
so if you do not use it, nor care to,
just ensure the packages are installed,
and if you use KVM, you might know all this,
and have it configured,
but I will not be using the Virtual Machine Manager GUI,
I will use the command line,
this will give you a different experience if you have never used Virish.

I define a few variables in my scripts, the Workspace is one:

```bash
# change the Root Folder to where you want all the GitHub, and Projects to go.
declare ThisRoofFolder; ThisRoofFolder="${HOME}";    
declare TheWorkSpace; TheWorkSpace="${ThisRoofFolder}/workspace/";    
```

Note that I cannot get all the tools installed on Arch Linux Manjaro at this time,
some that will deal with MXE, 
this is due to a failure in mingw-w64-libthai which is required by mingw-w64-harfbuzz,
at some point, this will get fixed.

```bash
Arch Linux
sudo pacman --noconfirm --needed -S base base-devel multilib-devel cmake make pkg-config wget gperf;
sudo pacman --noconfirm --needed -S icu harfbuzz harfbuzz-icu mesa lib32-mesa gedit;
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

# virsh
For development with VM, I would rather have it all on a separate hard drive, this makes it easier to manage,
if you take a hard drive and format it for ex4, and then mount it at runtime like this:

```bash
sudo pacman --noconfirm -R playonlinux;
sudo pacman --noconfirm -R gnu-netcat; 
sudo pacman --noconfirm --needed -S openbsd-netcat;
sudo pacman --noconfirm --needed -S playonlinux;
sudo pacman --needed -S ebtables;
sudo pacman --noconfirm --needed -S dhclient dnsmasq dmidecode bridge-utils vde2 libguestfs spice-protocol;
sudo pacman --noconfirm --needed -S qemu qemu-arch-extra qemu-block-gluster qemu-block-iscsi qemu-block-rbd;
sudo pacman --noconfirm --needed -S packagekit kexec-tools fmt qemu-guest-agent libvirt-storage-rbd;
sudo pacman --noconfirm --needed -S libvirt virt-viewer virt-manager virt-install extra/edk2-ovmf;
sudo pacman --noconfirm --needed -S vagrant spice-vdagent xf86-video-qxl edk2-armvirt libvirt-python; 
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

supermin patch may or may not be required, and I am not sure if it is required for virish command line,
but it is required for the Virual Machine Manager:

```bash
# Make sure you can run KVM on your machine
sudo dmesg | grep DMAR | grep "DMAR: IOMMU enabled";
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

gedit ~/.config/libvirt/libvirt.conf;
if [ ! -f /etc/polkit-1/rules.d/50-libvirt.rules ]; then sudo touch /etc/polkit-1/rules.d/50-libvirt.rules; fi

# Copy the text below and ensure it is in the config file:

sudo gedit /etc/polkit-1/rules.d/50-libvirt.rules;
```

```bash
/* Allow users in wheel group to manage the libvirt daemon without authentication */
polkit.addRule(function(action, subject) {
    if (action.id == 'org.libvirt.unix.manage' && subject.isInGroup('wheel')) {
            return polkit.Result.YES;
    }
});
```
Make sure you are in the libvirt group

```bash
sudo usermod -a -G libvirt "$(whoami)";
    
add_user_2_group "libvirt";
```

```bash
sudo modprobe -r kvm_intel;
sudo modprobe kvm_intel nested=1;
```

```bash
systool -m kvm_intel -v | grep nested  
# if should look like this:
# nested              = "Y"
# nested_early_check  = "N"
cat /sys/module/kvm_intel/parameters/nested 
# should say "Y"

vagrant plugin install vagrant-libvirt vagrant-share;
pip3 install virt-backup
sudo systemctl start libvirtd.service || { sudo systemctl restart libvirtd.service; } && { sudo systemctl status libvirtd.service; }
sudo systemctl enable libvirtd.service; sudo systemctl status libvirtd.service;
sudo systemctl start libvirtd.service || { sudo systemctl restart libvirtd.service; } && { sudo systemctl status libvirtd.service; }
sudo systemctl start virtlogd.socket || { sudo systemctl restart virtlogd.socket; } && { sudo systemctl status virtlogd.socket; } 
sudo systemctl enable virtlogd.socket; sudo systemctl status virtlogd.socket;
sudo systemctl start libvirtd.service || { sudo systemctl restart libvirtd.service; } && { sudo systemctl status libvirtd.service; }
virsh net-start default;
sudo virsh net-start default;
sudo cp -rv /etc/libvirt/libvirt.conf ~/.config/libvirt/ && sudo chown ${USER}:kvm ~/.config/libvirt/libvirt.conf
sudo systemctl start virtlogd.socket || { sudo systemctl restart virtlogd.socket; } && { sudo systemctl status virtlogd.socket; } 
sudo systemctl start libvirtd.service || { sudo systemctl restart libvirtd.service; } && { sudo systemctl status libvirtd.service; }
```

The best way to store Virtual Machine Cow files is on a separate hard drive,
this way if anything goes wrong, you have nothing to lose but your VM,
this is not so easy using the GUI, so I will not use it, instead, I will use the Command line,
and taking a blank formated hard drive in the ex4 format, 
just put in your UUI and reboot or sudo mount -a.

```bash
# run this and replace your YOUR_UID, then put this in your /etc/fstab file
sudo /sbin/blkid
UUID=YOUR_UID /media/KvmStorage ext4 defaults,noatime 0 2
sudo gedit /etc/fstab;
sudo mount -a;
```

You will have to modify the setting for the ram, size, and for "vcpus", giving it under half your threads, 
I make a folder called Linux to hold all my Linux iso files, 
then run this command to create a VM, and the command below it to start and pull up the viewer.

```bash
declare MY_KVM_NAME; MY_KVM_NAME="Ubuntu-Mate-Cinnamon-Hirsute-21_04";
declare MY_KVM_RAM; MY_KVM_RAM="12048";
declare MY_KVM_COW_PATH; MY_KVM_COW_PATH="/media/KvmStorage/Cows/images/Ubuntu-Mate-Cinnamon-Hirsute-21_04.qcow2";
declare MY_KVM_SIZE_GB; MY_KVM_SIZE_GB="333";
declare MY_KVM_VCPU; MY_KVM_VCPU="9";
declare MY_KVM_OS_TYPE; MY_KVM_OS_TYPE="linux"; 
declare MY_KVM_OS_VARIANT; MY_KVM_OS_VARIANT="generic"; 
declare MY_KVM_ISO_IMAGE; MY_KVM_ISO_IMAGE="/media/KvmStorage/Linux/ubuntu-mate-21.04-Hirsute-desktop-amd64.iso"; 
virt-install --name "$MY_KVM_NAME" --ram "$MY_KVM_RAM" --disk path="$MY_KVM_COW_PATH",size="$MY_KVM_SIZE_GB" --vcpus "$MY_KVM_VCPU" --os-type "$MY_KVM_OS_TYPE" --os-variant "$MY_KVM_OS_VARIANT" --console pty,target_type=serial --cdrom "$MY_KVM_ISO_IMAGE";
```
This is how you start it, it will leave an open terminal that I normally move to another workspace.

```bash
virsh start Ubuntu-Mate-Cinnamon-Hirsute-21_04 && virt-viewer -w Ubuntu-Mate-Cinnamon-Hirsute-21_04
```
I included my installation scripts in the extras folder, so you can see everything I install on my computer.

# Ubuntu
For testing Ubuntu, I used Mate, then upgraded it to Cinnamon, using KVM on Arch Linux Manjaro.

* New Hirsute Hippo 20.10 [https://ubuntu-mate.org/download/amd64/hirsute/](https://ubuntu-mate.org/download/amd64/hirsute/)
* LTS Focal Fossa   20.04 [https://ubuntu-mate.org/download/amd64/focal/](https://ubuntu-mate.org/download/amd64/focal/)
* LTS Bionic Beaver 18.04 [https://releases.ubuntu-mate.org/bionic/](https://releases.ubuntu-mate.org/bionic/)

```bash
# Ubuntu KVM Guest

sudo apt install -y qemu-guest-agent spice-vdagent

# Add Cinnamon, and remember to change to it on login, the icon to the upper right.

sudo apt install -y cinnamon-desktop-environment lightdm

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
sudo apt-get install -y libhdf5-dev doxygen doxygen-latex texlive-full libopenexr-dev libpcl-dev lmodern;
sudo apt-get install -y texlive-latex-base texlive-latex-recommended texlive-fonts-recommended texlive-latex-extra;
sudo apt-get install -y doxygen-gui doxygen-doc perl-tk default-jdk;

sudo apt update -y && sudo apt upgrade -y && sudo apt full-upgrade -y && sudo apt autoremove -y;
```

