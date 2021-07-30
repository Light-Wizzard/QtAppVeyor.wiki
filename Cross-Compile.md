# Cross-Compile
This section deals with Cross-Compiling on your local machine, 
the reason you would want to do this is to simulate what AppVeyor does on your local machine,
so I will talk about setting up Kernel Virtual Machine or KVM [http://Linux-KVM.org](http://Linux-KVM.org),
I will only cover running from a Linux Machine,
I have tried this from a Windows machine, 
and found that Windows runs better as a Virtual Machine or VM under KVM,
most Windows users are not comfortable with running Linux,
but the whole point here, 
is to run Ubuntu from a KVM,
and although we do not need a GUI,
since we will be doing everything from the Terminal,
I will set up Ubuntu Mate and install Cinnamon as the Desktop,
this is so that Windows users are not lost,
since this is as close to Windows as you will get.

I will talk about MXE, although I have yet to get it to work,
this page is in hope of finding out how to get it to work.

Index
1. [MXE](https://github.com/Light-Wizzard/QtAppVeyor/wiki/Cross-Compile#MXE)

# MXE

MXE (M cross environment) is a GNU Makefile that compiles a cross compiler and cross compiles many free libraries such as SDL and Qt.

[https://mxe.cc/](https://mxe.cc/)

My interest in this project, is to see if I can compile Windows applications on a Linux machine,
so far I ran into a roadblock on Arch Linux Manjaro with failing dependencies,
so I have set up 3 versions of Ubuntu for testing in a KVM.

On your local machine, you can compile it, 
or install it, I will talk about both experiences,
this takes a long time, so this is not for AppVeyor,
but your local machine only.

```
# Assumes you have a fold called workspace in the root of your home folder

cd "$HOME"; mkdir -p workspace; cd workspace;

git clone https://github.com/mxe/mxe.git; cd mxe;

# checks, downloads, and update

make check-requirements;
make download;
make update;
# The below command looks like it runs all the commands above
# This one you need to run to have both x64 and x86

# Static
make MXE_TARGETS='i686-w64-mingw32.static x86_64-w64-mingw32.static' qt5;
make MXE_TARGETS='i686-w64-mingw32.static x86_64-w64-mingw32.static';
# Shared
make MXE_TARGETS='x86_64-w64-mingw32.shared MXE_PLUGIN_DIRS=plugins/gcc10' qt5;
# GCC
make BUILD=x86_64-pc-linux-musl MXE_TARGETS='i686-w64-mingw32.static i686-w64-mingw32.shared' gcc
#
sudo make MXE_TARGETS="i686-w64-mingw32.static" qttools
sudo make MXE_TARGETS="x86_64-w64-mingw32.static" qttools
#
export PATH="${HOME}/workspace/mxe/usr/x86_64-w64-mingw32.static/qt5/bin":$PATH;
export PKG_CONFIG_PATH="${HOME}/workspace/QtAppVeyor/QtAppVeyor/build";
export PKG_CONFIG_PATH_i686_w64_mingw32_static="${HOME}/workspace/QtAppVeyor/QtAppVeyor/build";

export MXE="${HOME}/workspace/mxe/usr"
export PATH="$MXE/i686-w64-mingw32.static/bin:$MXE/x86_64-w64-mingw32.static/bin:$MXE/bin:$PATH"


# cd to project folder root and run
cd "${HOME}"/workspace/QtAppVeyor/QtAppVeyor";

# x64
${HOME}/workspace/mxe/usr/x86_64-w64-mingw32.static/qt5/bin/qmake
# or Sybolic link
x86_64-w64-mingw32.static-qmake-qt5

# x86
${HOME}/workspace/mxe/usr/i686-w64-mingw32.static/qt5/bin/qmake
# or Sybolic link
i686-w64-mingw32.static-qmake-qt5

make

# Later you can Update it by doing a

git pull

# Some commands you could run to Clean it up
make clean
make clean-junk
make clean-pkg
make cleanup-style

```

I did not get this to install on Arch Linux Manjaro, 
which is my normal Cinnamon Desktop, 
due to a failure in mingw-w64-libthai which is required by mingw-w64-harfbuzz.

```
Arch Linux
sudo pacman --noconfirm --needed -S base base-devel multilib-devel cmake make pkg-config wget gperf icu harfbuzz harfbuzz-icu mesa lib32-mesa;
sudo pacman --noconfirm --needed -S gcc autoconf automake make cmake ruby perl glibc lib32-glibc libc++ autoconf bison flex autogen git texinfo bash zlib;
sudo pacman --noconfirm --needed -S net-tools inetutils git lib32-openssl openssl clang lib32-clang llvm ninja python patch scons sed shellcheck;
sudo pacman --noconfirm --needed -S gcc autoconf automake net-tools inetutils doxygen gettext libtool libtiff zlib gd graphicsmagick;
sudo pacman --noconfirm --needed -S fontconfig freetype2 lib32-fontconfig lib32-freetype2 xorg-fonts-type1 p7zip unzip zip lzip bzip2;
sudo pacman --noconfirm --needed -S yasm mingw-w64-binutils mingw-w64-crt mingw-w64-gcc mingw-w64-headers mingw-w64-winpthreads autoconf-archive libdatrie;
sudo pacman --noconfirm --needed -S base-devel mono mono-tools xterm wine-staging playonlinux winetricks wine-gecko wine-mono zenity unixodbc wine-nine;
yay --noconfirm --needed -S mingw-w64-libdatrie mingw-w64-configure mingw-w64-bzip2 mingw-w64-zlib fail2ban rsync cppcheck tidy npm;
sudo winetricks --self-update;
yay --noconfirm --needed -S q4wine dxvk-bin mono-basic wineasio wine-installer wine-browser-installer wine-libusb-git wine-mono-gecko-version-fix;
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

For testing Ubuntu, I used Mate, then upgraded it to Cinnamon, using KVM on Arch Linux Manjaro.

*     Hirsute Hippo 20.10 [https://ubuntu-mate.org/download/amd64/hirsute/](https://ubuntu-mate.org/download/amd64/hirsute/)
* LTS Focal Fossa   20.04 [https://ubuntu-mate.org/download/amd64/focal/](https://ubuntu-mate.org/download/amd64/focal/)
* LTS Bionic Beaver 18.04 [https://releases.ubuntu-mate.org/bionic/](https://releases.ubuntu-mate.org/bionic/)

```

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

```
# Note: I have seen "bash: - : invalid option" on Ubuntu 20.04, but it still runs the commands, run the below.
if [ ! -f ~/.bash_aliases ]; then touch ~/.bash_aliases; fi; echo "alias python=python2;" >> ~/.bash_aliases; alias python=python3;
if [ -f /usr/bin/python2 ]; then sudo ln -s /usr/bin/python2 /usr/bin/python; fi
or
if [ ! -f ~/.bash_aliases ]; then touch ~/.bash_aliases; fi; echo "alias python=python3;" >> ~/.bash_aliases; alias python=python3;
if [ -f /usr/bin/python3 ]; then sudo ln -s /usr/bin/python3 /usr/bin/python; fi

# FIXME
sudo apt-get install -y qt5-default

sudo apt-get install -y software-properties-common lsb-release build-essential libfontconfig1 mesa-common-dev libglu1-mesa-dev checkinstall check wine;

# 20 and above
sudo apt-get install -y wine;
# 18 and below
sudo apt-get install -y wine-stable;

# python 2
sudo apt-get install -y python-dev;
# python 3
sudo apt-get install -y python3 python-dev python3-dev;
sudo apt-get install -y libxml2-dev libxslt1-dev zlib1g-dev python-pip;
sudo apt-get install -y autoconf automake autopoint bash bison bzip2 flex gcc g++ gettext gperf openssl git binutils cmake make intltool libtool lzip;
sudo apt-get install -y p7zip-full patch perl ruby unzip wget cmake-doc ninja-build;
sudo apt-get install -y libffi-dev libltdl-dev libssl-dev libxml-parser-perl pkg-config scons sed xz-utils libgdk-pixbuf2.0-0 libtool-bin;
sudo apt-get install -y g++-multilib libc6-dev-i386 clang fail2ban rsync cppcheck tidy npm;
sudo apt-get install -y g++-7-multilib g++-multilib gcc-7-multilib gcc-multilib lib32asan4 lib32atomic1 lib32cilkrts5 lib32gcc-7-dev lib32gcc1;
sudo apt-get install -y lib32gomp1 lib32itm1 lib32mpx2 lib32quadmath0 lib32stdc++-7-dev lib32stdc++6 lib32ubsan0;
sudo apt-get install -y libc6-dev-i386 libc6-dev-x32 libc6-i386 libc6-x32 libx32asan4 libx32atomic1 libx32cilkrts5 libx32gcc-7-dev;
sudo apt-get install -y libx32gomp1 libx32itm1 libx32quadmath0 libx32stdc++-7-dev libx32stdc++6 libx32ubsan0;



# Failed on 21.01, 20.04, and 18.04
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 86B72ED9;
sudo add-apt-repository -y "deb [arch=amd64] https://pkg.mxe.cc/repos/apt `lsb_release -sc` main";
sudo apt-get update -y && sudo apt-get upgrade -y;
sudo apt autoremove;

apt-cache search 'mxe.*sdl_net';
sudo apt-get install mxe-{i686,x86-64}-w64-mingw32.{static,shared};
PATH=/usr/lib/mxe/usr/bin:$PATH; 
x86_64-w64-mingw32.static-gcc --version
# To removed it
sudo apt-get remove -y mxe-{i686,x86-64}-w64-mingw32.{static,shared}; sudo apt autoremove -y;

```

Fail2ban should be on all Linux distributions.

```
if [ ! -f /etc/fail2ban/jail.local ]; then
    sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local;
    echo "bantime = 3666h\n maxretry = 3\nignoreip = 127.0.0.1/8" | sudo tee -a "/etc/fail2ban/jail.local" > /dev/null;
fi
sudo systemctl start fail2ban || sudo systemctl restart fail2ban;
sudo systemctl status fail2ban;
sudo systemctl enable fail2ban;
```
