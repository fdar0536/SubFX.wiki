## Introduction

This is core library for SubFX, a modified version of [Yutils](https://github.com/Youka/Yutils).  
The entire library is written in c++, you can bind to another language rather than Python.  

## Menu

- [Dependencies](#Dependencies)
- [Documents](#Documents)

## Dependencies

- C++14
- [Boost C++ Libraries](https://www.boost.org)
  - Regex with [ICU](http://site.icu-project.org)
  - Lexical Cast
  - Locale (Windows only)
- [Pango](https://pango.gnome.org) (Non-Windows only)
- [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page)
- [BLAS api](https://en.wikipedia.org/wiki/Basic_Linear_Algebra_Subprograms) (Optional)
  - for example: [LAPACK](https://www.netlib.org/lapack), [OpenBLAS](https://github.com/xianyi/OpenBLAS), [Intel MKL](https://software.intel.com/en-us/mkl)
- [pybind11](https://github.com/pybind/pybind11) (Optional)
- [Python3](https://www.python.org) or later (Optional)

## Documents

Please refer to [here](https://github.com/fdar0536/SubFX/wiki/YutilsCpp-Docs).