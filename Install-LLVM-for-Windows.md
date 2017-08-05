# Welcome

The intention of this guide is to install LLVM for Windows without any bits and pieces.

## About
There are many explanations and instructions how to install llvm for windows in the internet.
If you are not interested in compiling LLVM on your own, then you can follow this simple guide.

## Install Visual Studio 
1. Install Visual Studio **2015** !! (2017 did not work for me)
2. Open VS and Create -> New Project -> Visual C++
- Click _Install Visual C++ 2015 Tools for Windows Desktop_ (if possible)
- Create an console application and test your Visual Studio C++ 2015 Toolchain

## Install LLVM
1. goto [LLVM Releases](http://releases.llvm.org/) and choose the latest but not current version
2. Download LLVM for Windows x64
3. Install LLVM with **ADD to PATH**
4. I recommend to let destination target as it is

Thats it. Now you have some binaries in `C:\Program Files\LLVM\bin`


## Testing LLVM
1. Create a `hello.cpp` with 
```c
#include <stdio.h>

int main( int argc, const char* argv[] )
{
  printf("Hello World \n\r");
}
```
2. Open CMD and navigate into this folder
3. `clang++ main.cpp` (creates a `a.exe`)
