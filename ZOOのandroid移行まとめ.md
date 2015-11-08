８月中旬から、コツコツ移行行い、気づいたらもうすぐ３ヶ月なりそう。
たくさん動かないバグやbuildできない問題がありましたが、一応動かせることができた。
今までははまった内容を少しまとめます。


##sdk_boxはgun_stlしか動かない
```
    system          -> Use the default minimal system C++ runtime library.
    gabi++_static   -> Use the GAbi++ runtime as a static library.
    gabi++_shared   -> Use the GAbi++ runtime as a shared library.
    stlport_static  -> Use the STLport runtime as a static library.
    stlport_shared  -> Use the STLport runtime as a shared library.
    gnustl_static   -> Use the GNU STL as a static library.
    gnustl_shared   -> Use the GNU STL as a shared library.
    c++_static      -> Use the LLVM libc++ as a static library.
    c++_shared      -> Use the LLVM libc++ as a shared library.
```