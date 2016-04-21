## Requirements ##

 1. Install the self-descriptive [linux-ios-toolchain](https://github.com/waneck/linux-ios-toolchain) (instructions are on the github page)
 2. Download and extract the iOS SDK (I used https://ios-toolchain-based-on-clang-for-linux.googlecode.com/files/iPhoneOS5.0.sdk.tar.xz ). For the rest of the tutorial, `SDK_PATH` will refer to where you extracted the iOS SDK to
 3. Run `ios-clang` and paste the path where you extracted the iOS SDK to when it asks
 4. Clone or download the `master` branch of https://github.com/kennytm/iphone-private-frameworks/tree/master, and copy the contents of the IOKit directory to `SDK_PATH/usr/include/IOKit/`
 5. To fix a compiling error, edit `SDK_PATH/usr/include/IOKit/IOTypes.h`, and comment out `#include <libkern/OSTypes.h>`

## CMake Toolchain ##

In order to build openlux, we must have a CMake toolchain file. Here's mine:

    set(CMAKE_SYSTEM_NAME Darwin)
    set(CMAKE_SYSTEM_VERSION 1)
    
    set(CMAKE_C_COMPILER ios-clang)
    set(CMAKE_CXX_COMPILER ios-clang++)
    
    set(_CMAKE_TOOLCHAIN_PREFIX "arm-apple-darwin-")
    set(_CMAKE_TOOLCHAIN_SUFFIX "")
    set(_CMAKE_TOOLCHAIN_LOCATION /usr/bin/)
    
    set(SDK_ROOT !!!SDK_PATH!!!)
    set(CMAKE_FIND_ROOT_PATH "${SDK_ROOT}")
    
    set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
    set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
    set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)

Replace `!!!SDK_PATH!!!` with the path to the SDK you downloaded. You might also want to change `_CMAKE_TOOLCHAIN_LOCATION` if you installed the toolchain to a prefix other than `/usr`.

## Compiling ##

Once that's done, simply create a build directory (`mkdir build && cd build`), invoke CMake with the toolchain (`cmake -DCMAKE_TOOLCHAIN_FILE=path/to/toolchain ..`), compile (`make`), and the executable should be in `src/openlux` :)

## Running ##

Copy the executable to your iDevice (I used FTP for this), and invoke openlux via SSH (unless you are sure that it works, run it over SSH; if the display is garbled, you don't want to use the terminal). If you modify the binary, remove the original binary before replacing it, if not, you'll run into a `Killed: 9` error.

### My display is garbled/black, what should I do? ###

Try these:

 * `openlux -R`
 * Make sure you have UIKit Tools installed, and run `iomfsetgamma 1. 1. 1.` (you'll have had to run it before running `openlux` in the first place though)
 * If you have f.lux, enable f.lux
 * Reboot the device (`reboot` via SSH or hold the power button)