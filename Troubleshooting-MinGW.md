## Compilation errors or linkage errors by std::filesystem
Many MinGW distros now have some problems with `std::filesystem`. To fix the problems, the simplest way is to use MSYS2(http://www.msys2.org/).

To fix the problems using other MinGW distros, please rebuild nana with `-std=c++11`/`-std=c++14`. When `C++17` is required, `-std=c++17` is still allowed if you use `boost::filesystem` /`nana::filesystem` instead of `std::filesystem`. There is simple troubleshooting guide that should resolve the problems.

```C++
//Generate a makefile, the generated makefile default enables C++17
cmake C:\nana -G "MinGW Makefiles" -DNANA_CMAKE_NANA_FILESYSTEM_FORCE=1

//Then call make to build nana
mingw32-make

//Compile your program. Suppose the libnana.a is in current folder.
g++ -o program program.cpp -s -std=c++17 -L./ -lnana -lgdi32 -lcomdlg32 -IC:\nana\include -DNANA_FILESYSTEM_FORCE
```

* `-DNANA_CMAKE_NANA_FILESYSTEM_FORCE=1` is to generate a makefile that uses `nana::filesystem`.
* `-DNANA_FILESYSTEM_FORCE` is to enable `nana::filesystem` for your program.

But `nana::filesystem` is a compact implementation of `std::filesystem`. When you need complete functionalities on `std::filesystem`, we recommand you to use `boost::filesystem`. The two options for `boost::filesystem` are:

* `-DNANA_CMAKE_BOOST_FILESYSTEM_FORCE=1`
* `-DBOOST_FILESYSTEM_FORCE`

