
# autoconf (auto make tools)

install autoconf automake libtool


# linux 32 (ubuntu 64bit)

sudo apt-get install gcc-multilib
./build-linux32.sh

# window 32 (ubuntu 64bit/wsl ubuntu 64bit)

sudo apt-get install -y mingw-w64
./build-win32.sh

# macOS 32 (macOS 10.13 64bit, don't use 10.14, as it doesn't produce 32bit libs)

./build-macos32.sh

* use `brew` to install `auto make tools`, but don't install gmp
