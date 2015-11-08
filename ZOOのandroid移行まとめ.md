８月中旬から、コツコツ移行行い、気づいたらもうすぐ３ヶ月なりそう。
たくさん動かないバグやbuildできない問題がありましたが、一応動かせることができた。
今までははまった内容を少しまとめます。

##基本
###ファイル説明
移行する時、重要なファイルは
 - Android.mk ： **あなたの**android projectをcomplieする時必要なファイルとlibの定義
 - Application.mk　：　**システムの**android projectをcomplieする時必要なファイルとlibの定義
 - AndroidManifest.xml android権限系やプラグインなど関連の設定
 - *.properties　：関連ファイルやlibのパス設定など
詳細の説明：http://android.mk/

###cocos_studioを使う時
```
LOCAL_WHOLE_STATIC_LIBRARIES += cocostudio_static
```

###CPPファイルを一括で全部入れる
```
CPP_FILES := $(shell find $(LOCAL_PATH)/../../Classes -name *.cpp)
LOCAL_SRC_FILES := hellocpp/main.cpp \
LOCAL_SRC_FILES += $(CPP_FILES:$(LOCAL_PATH)/%=%)
```

###その他のinclude(boostなど)
```
LOCAL_C_INCLUDES += $(LOCAL_PATH)/../../cocos2d/cocos/ui
```


##NDK build error
以下の説明は基本cocos compile -p androidベースでやっている。
NDK buildする時、エラーメッセージも表示されないので、「NDK build failed」だけが表示されて、非常に分かりづらい  
NDK build errorの時、以下の原因が考えられる。 
 
###build-cfg.jsonが正しく設定されていない
cocosソースとpre-buildはNDK_module_pathが番う、基本cocos sourceからbuildすると、最低以下の内容を設定する必要がある。
```
  "ndk_module_path" :[
        "../cocos2d",
        "../cocos2d/cocos",
        "../cocos2d/external"
    ],
```

###ant pathやsdk pathなど環境変数が正しく設定されていない
 .bashRcを一回全部消して、cocosのdirの下のsteup.pyから一から設定し直すことがオススメ。  

###project.propertiesに間違えた属性を設定した。
sdk_boxを使って、自動設定を行う時、たまにproject.propertiesに不適切なパスを書かれたことがある。
その時、そのパスを直したら、うまく動かすことができる。
  
###sdk関連のAPIやツールがインストールがされていない
android SDKをdownloadした後、SDK managerを開いて、関連のAPIとplatform toolsをインストールする必要がある。
IAPを使う時、google-play-services_libをも必要になる。

以上４点がクリアできれば、基本ファイルをbuildのところに入るとおもいます。

##build ERROR
###std::to_stringやstd::stoiなどmethodがandroid buildする時使えない
```
   int i = 10;
    std::stringstream name;
    name << "name_" << i;
    std::string myName = name.str(); //name_10
```
代わりにstringstreamを使う
参考:http://qiita.com/hp0me/items/349fb50ebed2d3d468be

###sdk_boxはgunstl_shared or guntsl_staticしか動かない
SDK_Box:cocos2dのプラグインを自由にinstallできるツール。rubyのgemみたいが、可用率非常に低い！
http://sdkbox-doc.github.io/en/
sdk_boxのプラグインはgunstl系のコンパイルしか通らない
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

###org.cocos2dx.lib.Cocos2dxActivity not found
```
cp -r cocos2d/cocos/platform/android/java/src proj.android/src
```

###antエラーbuild.xmlの中にエラーが出た
基本パスの問題、その関連のパスが正しく設定されたかどうかを確認する。

##Running ERROR
###unknown reloc type 160 ERROR
NDK buildのバグらしい、実際ndk10eで動かす時、このようなエラーが出た。10cに変わると治る
参考：http://stackoverflow.com/questions/32469210/r-sh-got32-unexpected-by-android-loader-for-atomic-exchange

##gunstl_系のコンパイルはshared_ptrがおかしい
明示的に#include <memory>にする必要がある。shared_ptrが使える条件はGCCのバージョンが高い、つまりcplusplus > 201103。
コンパイルができても、実際point回収する時がcrashする。(C++staticはその問題がない)おそらく、shared_ptrの使用が何か違うかも。
```
#if __cplusplus >= 201103L
#  include <exception>        	  // std::exception
#  include <typeinfo>         	  // std::type_info in get_deleter
#  include <iosfwd>           	  // std::basic_ostream
#  include <ext/atomicity.h>
#  include <ext/concurrence.h>
#  include <bits/functexcept.h>
#  include <bits/stl_function.h>  // std::less
#  include <bits/uses_allocator.h>
#  include <type_traits>
#  include <functional>
#  include <debug/debug.h>
#  include <bits/unique_ptr.h>
#  include <bits/shared_ptr.h>
#  if _GLIBCXX_USE_DEPRECATED
#    include <backward/auto_ptr.h>
#  endif
#else
#  include <backward/auto_ptr.h>
#endif
```
参考：http://blog.csdn.net/dreamcs/article/details/42921839

#より良いandroidシフトする方
1.環境をまっさらにして、基本なandroidの環境を整える。（NDK，sdkなどなど）
2.関連ツールを整備する（eclipseのApplication native のdebug機能が使えると一番）
3.関連プラグインを入れる。（最初の状態は一番入れやすい）
4.コードを盛り込む
5.コード上androidところの不具合を修正。

#感想
環境整備が大変、eclipseが使えにくい、バージョンとpluginがとても多い。