## Prerequisites

Some scripts in the `/scripts` folder need Python 3.*, others are shell scripts. Most can be used just for convenience (see [Useful scripts](#useful-scripts)) but are not necessary for kASA.

You can use the system specific pre-compiled binaries in the `/bin` folder but I cannot guarantee that they will be universal enough to run on your system as well.

Note, that kASA is a console application so if you want to use these binaries, you must either use a terminal (Linux, macOS, Linux Subsystem for Windows) or PowerShell (Windows). A GUI may be implemented, depending on the amount of requests in the [poll](https://github.com/SilvioWeging/kASA/issues/1). If you're using the PowerShell, don't forget to add ".exe" at the end of each call to kASA: `.\<path to kASA>\kASA.exe`.

If you need to compile the code, you'll definitely need a C\+\+ compiler that supports C\+\+11 or if possible C\+\+17 (for `filesystem` and `execution`). I successfully tested it with Visual Studio 2017/2019 (using C\+\+17 is necessary for this since `experimental\filesystem` is deprecated), GCC version 6.1, LLVM/Clang 9.0 and Apple Clang 9.0. [Here](https://en.cppreference.com/w/cpp/compiler_support) is a table showing if your version is sufficient. On Linux and macOS, cmake is needed as well.

kASA depends on the [STXXL](https://stxxl.org/) and [Gzstream](https://www.cs.unc.edu/Research/compgeom/gzstream/) but contains all necessary files so you don't need to download those.

Last but not least: kASA provides an error (starts with "ERROR: ") and an output (starts with "OUT: ") stream. You can seperate them with 2> or 1>.

## Setup

### Linux

Install cmake if you haven't already.

Open a terminal and navigate to the folder in which you would like to have kASA.

Clone the repository with `git clone https://github.com/SilvioWeging/kASA.git`.

First, build the zlib by going into the folder `zlib`.

Call `chmod +x configure` to give the file `configure` execution rights.

Create the folder `zlibBuild` with `mkdir zlibBuild` and `cd` into it.

Type `../configure` and after that `make`.

Now for kASA itself, please type the following commands:

* `cd <installPath>/build` (or create/rename the folder)
* `cmake -DCMAKE_BUILD_TYPE=Release ..`
* `make`

### macOS

If you have Clang with LLVM installed (check with `clang --version`, is usually included in Xcode) do the same as above (Linux).

Should you prefer the GCC toolchain or don't have cmake installed, the following steps might be helpful:

* [Command Line Tools](http://osxdaily.com/2014/02/12/install-command-line-tools-mac-os-x/)
* [Homebrew](https://brew.sh/)
* [GCC](https://discussions.apple.com/thread/8336714)
* cmake: open a terminal and type `brew install cmake`

Afterwards, please type this into your terminal:
```
	export CC=/usr/local/bin/gcc
	export CXX=/usr/local/bin/g++
```
and proceed as in the Linux part starting from "Clone ...".


### Windows

If you only wish to use the .exe, you still need the Visual C++ Redistributable from [here](https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0).
It can then be called via the PowerShell since it has no GUI (yet). 
If you want to build the project with Visual Studio instead, please do the following:

Clone the repository and open the file `slnForVS/kASA.sln` with Visual Studio 2019.

Do [this](https://docs.microsoft.com/en-us/cpp/windows/how-to-use-the-windows-10-sdk-in-a-windows-desktop-application?view=vs-2017) to update to your Windows SDK-Version.

Switch to Release mode with x64.

Build the project.

Change Parameters in Property Page &rarr; Debugging &rarr; Command Arguments.

You don't need to include "kASA" at the beginning like in the examples. Just start right with the mode e.g. `identify` when specifying parameters.

Run without debugging.