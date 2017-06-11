* [Introduction](#introduction)
* [Installing clang](#installing-clang)
  * [Building libc++](#building-libc)
* [Building Nana](#building-nana)
* [Using Nana](#using-nana)

# Introduction
This article describes how to compile Nana with clang and libc++. The clang version is 5.0, which currently is a development branch.

# Installing clang
The [llvm.org](http://www.llvm.org) provides prebuilt clang for Debian and Ubuntu. My Linux distro is LinuxMint, so I chose the `Trusty` packages. Refer to [http://apt.llvm.org](http://apt.llvm.org/) for other packages.

Add the repo to the apt sources.list:

`sudo vi /etc/apt/sources.list`

Add the following line:

`deb http://apt.llvm.org/trusty/ llvm-toolchain-trusty main`

This is a development branch for clang 5.0. Save the modification.

Update the lists:

`sudo apt-get update`

Then install clang 5:

`sudo apt-get install clang-5.0 lldb-5.0 lld-5.0`

Finally, please wait for minutes...After that, you can verify clang in terminal with following command.

`clang++-5.0`

## Building libc++
Building and installing `libc++` is very easy. Follow the steps described at [http://libcxx.llvm.org/docs/BuildingLibcxx.html](http://libcxx.llvm.org/docs/BuildingLibcxx.html). Don't forget `libc++abi`.

If you need to compile Nana with `libstdc++`, you can ignore this step.

# Building Nana
Download the Nana from the latest hotfix branch(hotfix-1.5.1). This is important, because it includes some fixes for clang 5.0.

Extract the zip file, open the makefile:

`vi <nana-path>/build/makefile/makefile`

Modify the following lines for clang 5.0
```
#GCC= g++
GCC = clang++-5.0

#CXXFLAGS= -g -fexceptions -std=c++11 -Wall -Wextra -Wunused-variable -Wfatal-errors
CXXFLAGS= -g -fexceptions -std=c++14 -stdlib=libc++ -isystem /usr/local/include/c++/v1 -Wall -Wextra -Wunused-variable -Wfatal-errors
```
Save the modifications, then `make`, libnana.a will be generated.

# Using Nana
Create a `use-nana.cpp` file

`vi use-nana.cpp`

Then edit the file
```
#include <nana/gui.hpp>

int main()
{
	using namespace nana;

	form fm;
	drawing{fm}.draw([](paint::graphics& graph){
		graph.string({10, 10}, "Hello, Nana C++ Library", colors::white);
	});

	fm.show();
	exec();
}
```

Compile the program:

`clang++-5.0 use-nana.cpp -o use-nana -std=c++14 -stdlib=libc++ -isystem /usr/local/include/c++/v1 -I<nana-path>/include -L<nana-path>/build/bin -lnana -lX11 -lpthread -lrt -lXft -lfontconfig -lc++experimental -lc++`

Run the program. The `libc++` is default install in path `/usr/local/lib`, but the path is not the library path in LinuxMint. So I run the `use-nana` with following command.

`LD_LIBRARY_PATH=LD_LIBRARY_PATH:/usr/local/lib ./use-nana`
