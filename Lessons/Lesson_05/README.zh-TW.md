[English](README.md) | 繁體中文

先前要建置套件中的模組時，我們使用的是類似這樣的命令：
```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --module=UefiLessonsPkg/HelloWorld/HelloWorld.inf \
        --arch=X64 \
        --buildtarget=RELEASE \
        --tagname=GCC5
```

這串命令有點長，來簡化它吧。

首先，可以省略命令中的 `module` 選項，每次都編譯整個套件及其所有模組：

```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --arch=X64 \
        --buildtarget=RELEASE \
        --tagname=GCC5
```

當我們用以下命令初始化環境時：
```
. edk2setup.sh
```
> 譯註：原文寫作 `edk2setup.sh`，但 edk2 中的指令稿名稱是 `edksetup.sh`（第二課的用法正確），執行時請用 `. edksetup.sh`。

edk2 資料夾中會建立 `Conf` 目錄，並在裡面放入一些檔案。
同時也會建立環境變數 `CONF_PATH`，指向新建立的 `Conf` 資料夾。

目前我們關注的是 `Conf/target.txt` 檔案。
它預設含有許多註解（以 `#` 符號開頭的行），並預先填好以下的值：
```
ACTIVE_PLATFORM       = EmulatorPkg/EmulatorPkg.dsc
TARGET                = DEBUG
TARGET_ARCH           = IA32
TOOL_CHAIN_CONF       = Conf/tools_def.txt
TOOL_CHAIN_TAG        = VS2015x86
BUILD_RULE_CONF = Conf/build_rule.txt
```

我們可以把所有建置命令的選項都寫進這個檔案，讓日常工作更輕鬆：
```
ACTIVE_PLATFORM       = UefiLessonsPkg/UefiLessonsPkg.dsc
TARGET                = RELEASE
TARGET_ARCH           = X64
TOOL_CHAIN_CONF       = Conf/tools_def.txt
TOOL_CHAIN_TAG        = GCC5
BUILD_RULE_CONF = Conf/build_rule.txt
```

之後，只要一個命令就能建置套件及其所有模組：
```
build
```
