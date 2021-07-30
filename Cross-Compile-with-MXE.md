# Cross-Compile
I will talk about MXE, although I have yet to get it to work,
this page is in hope of finding out how to get it to work,
so I can update it to show how it does work.

# MXE

MXE (M cross environment) is a GNU Makefile that compiles a cross compiler and cross compiles many free libraries such as SDL and Qt.

[https://mxe.cc/](https://mxe.cc/)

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

