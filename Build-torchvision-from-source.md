# env

base on docker rv_ub20_build:1.4

# build torch

Compiling torchvision will depend on torch, so compile torch first.

Download source code:

``` bash
git clone git@github.com:pytorch/pytorch.git
```

checkout branch v2.0.0 and build whl

```bash
python3 setup.py bdist_wheel
```

After compilation, Will be generated: dist/torch-2.0.0a0+gitc263bd4-cp310-cp310-linux_riscv64.whl

## gcc 12 compile error

``` bash
In file included from /usr/include/c++/12/bits/stl_uninitialized.h:63,
                 from /usr/include/c++/12/memory:65,
                 from /mnt/git/github/pytorch/third_party/googletest/googletest/include/gtest/gtest.h:57,
                 from /mnt/git/github/pytorch/test/cpp/api/dataloader.cpp:1:
In static member function ‘static _Tp* std::__copy_move<_IsMove, true, std::random_access_iterator_tag>::__copy_m(const _Tp*, const _Tp*, _Tp*) [with _Tp = long unsigned int; bool _IsMove = false]’,
    inlined from ‘_OI std::__copy_move_a2(_II, _II, _OI) [with bool _IsMove = false; _II = const long unsigned int*; _OI = long unsigned int*]’ at /usr/include/c++/12/bits/stl_algobase.h:495:30,
    inlined from ‘_OI std::__copy_move_a1(_II, _II, _OI) [with bool _IsMove = false; _II = const long unsigned int*; _OI = long unsigned int*]’ at /usr/include/c++/12/bits/stl_algobase.h:522:42,
    inlined from ‘_OI std::__copy_move_a(_II, _II, _OI) [with bool _IsMove = false; _II = __gnu_cxx::__normal_iterator<const long unsigned int*, vector<long unsigned int> >; _OI = __gnu_cxx::__normal_iterator<long unsigned int*, vector<long unsigned int> >]’ at /usr/include/c++/12/bits/stl_algobase.h:529:31,
    inlined from ‘_OI std::copy(_II, _II, _OI) [with _II = __gnu_cxx::__normal_iterator<const long unsigned int*, vector<long unsigned int> >; _OI = __gnu_cxx::__normal_iterator<long unsigned int*, vector<long unsigned int> >]’ at /usr/include/c++/12/bits/stl_algobase.h:620:7,
    inlined from ‘std::vector<_Tp, _Alloc>& std::vector<_Tp, _Alloc>::operator=(const std::vector<_Tp, _Alloc>&) [with _Tp = long unsigned int; _Alloc = std::allocator<long unsigned int>]’ at /usr/include/c++/12/bits/vector.tcc:244:21:
/usr/include/c++/12/bits/stl_algobase.h:431:30: error: argument 1 null where non-null expected [-Werror=nonnull]
  431 |             __builtin_memmove(__result, __first, sizeof(_Tp) * _Num);
      |             ~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/usr/include/c++/12/bits/stl_algobase.h:431:30: note: in a call to built-in function ‘void* __builtin_memmove(void*, const void*, long unsigned int)’
cc1plus: some warnings being treated as errors
```

Modify the cmake of the test and add options to avoid

``` cmake
diff --git a/test/cpp/api/CMakeLists.txt b/test/cpp/api/CMakeLists.txt
index 6b801a07318..9d4501584e6 100644
--- a/test/cpp/api/CMakeLists.txt
+++ b/test/cpp/api/CMakeLists.txt
@@ -80,6 +80,7 @@ if(NOT MSVC)
   target_compile_options_if_supported(test_api "-Wno-maybe-uninitialized")
   # gcc gives nonsensical warnings about variadic.h
   target_compile_options_if_supported(test_api "-Wno-unused-but-set-parameter")
+  target_compile_options_if_supported(test_api "-Wno-nonnull")
 endif()
```

# build torchvision from source

download source code

```bash
git clone git@github.com:pytorch/vision.git
```

checkout v0.15.1, and build

```bash
python3 setup.py bdist_wheel
```

After compilation, Will be generated: dist/torchvision-0.15.1a0-cp310-cp310-linux_riscv64.whl

You need to install libpng-dev and libjpeg-dev before compiling torchvision, otherwise an error will occur when using the io module.

# run

When importing torchvision, it depends on some dynamic libraries

* libgomp.so.1
* libjpeg.so.8
* libopenjp2.so.7

Can be copied from docker's /usr/lib/riscv64-linux-gnu
