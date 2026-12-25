[English](README.md) | 繁體中文

上一課我們建置了一個 TianoCore 原始碼中已經內建的應用程式。

這一課，我們要一步步做出自己的應用程式。
我們要寫的是可以在 UEFI shell 中執行的 UEFI 應用程式。

先為應用程式建立目錄：
```
mkdir SimplestApp
```

接著為應用程式建立 `*.c` 原始檔，內容如下：
```
$ cat SimplestApp/SimplestApp.c

EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  return EFI_SUCCESS;
}
```

再來需要建立 edk2 應用程式的設定檔。在 edk2 中，這類設定以 `*.inf` 格式表示。
INF 檔可以包含多個區段：
- Defines
- Sources
- Packages
- LibraryClasses
- Guids
- Ppis
- Protocols
- FeaturePcd
- Pcd
- ...

不過以目前這個最精簡的範例來說，我們只需要關注其中幾個：
- Defines - 這個區段包含模組的基本描述，其中有以下欄位：

BASE_NAME - 應用程式的名稱

FILE_GUID - 如先前所述，UEFI 使用 GUID 來識別各個元件。你可以用免費的線上 GUID 產生器 <https://www.guidgenerator.com/> 取得隨機的 GUID，或直接使用 `uuidgen` 命令列工具：
```
$ uuidgen
e7218aab-998e-4d88-af9b-9573a5bf90ea
```
MODULE_TYPE - 我們要建置的是可以從 UEFI shell 執行的應用程式，因此這裡使用 `UEFI_APPLICATION`。UEFI 應用程式就像是可以從 shell 執行的簡單程式：它會被載入到某個記憶體位址，執行後回傳結果，之後所占用的記憶體就會被釋放。這個欄位也可以填其他值，例如 UEFI_DRIVER，差別在於驅動程式載入後，即使執行完畢仍會留在記憶體中。
其他可用的值列於：<https://edk2-docs.gitbook.io/edk-ii-inf-specification/appendix_f_module_types>

ENTRY_POINT - `*.c` 原始檔中主函式的名稱。我們的主函式叫做 `UefiMain`，所以這裡就填這個值。

- Sources - edk2 模組的原始檔
- LibraryClasses - 這個最精簡的範例需要引入 `UefiApplicationEntryPoint` 函式庫類別（library class）
- Packages - `MdePkg/MdePkg.dec` 是提供基本 UEFI 服務的 edk2 套件，其中包含編譯我們的套件所需的 `UefiApplicationEntryPoint`。

vi SimplestApp/SimplestApp.inf
```
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = SimplestApp
  FILE_GUID                      = 4a298956-fbe0-47fb-ae3a-2d5a0a959a26
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = UefiMain

[Sources]
  SimplestApp.c

[Packages]
  MdePkg/MdePkg.dec

[LibraryClasses]
  UefiApplicationEntryPoint
```
「Module Information (INF) File」（模組資訊檔）的完整規格請見 <https://edk2-docs.gitbook.io/edk-ii-inf-specification/>

建立 INF 檔之後，還需要把應用程式加入某個套件，才能進行建置。

我們還沒有自己的套件，所以先把它加入先前編譯過的 `OvmfPkg/OvmfPkgX64.dsc`。
在 Components 區段中加入應用程式 `*.inf` 檔的路徑：
```
 ################################################################################
 [Components]
+  SimplestApp/SimplestApp.inf
   OvmfPkg/ResetVector/ResetVector.inf

```

然後建置 OVMF：
```
build --platform=OvmfPkg/OvmfPkgX64.dsc --arch=X64 --buildtarget=RELEASE --tagname=GCC5
```

編譯好的應用程式會放在 `Build/OvmfX64/RELEASE_GCC5/X64` 目錄中：
```
$ ls -lh Build/OvmfX64/RELEASE_GCC5/X64/SimplestApp.efi
-rw-r--r-- 1 kostr kostr 832 Jun 13 10:14 Build/OvmfX64/RELEASE_GCC5/X64/SimplestApp.efi
```

建立一個要提供給 UEFI shell 使用的資料夾，並把應用程式複製進去：
```
mkdir ~/UEFI_disk
cp Build/OvmfX64/RELEASE_GCC5/X64/SimplestApp.efi ~/UEFI_disk
```

現在，掛上這個資料夾來執行 OVMF：
```
$ qemu-system-x86_64 -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC5/FV/OVMF.fd \
                     -drive format=raw,file=fat:rw:~/UEFI_disk \
                     -nographic \
                     -net none
```

順利的話，你會看到類似以下的畫面：
```
UEFI Interactive Shell v2.2
EDK II
UEFI v2.70 (EDK II, 0x00010000)
Mapping table
      FS0: Alias(s):HD0a1:;BLK1:
          PciRoot(0x0)/Pci(0x1,0x1)/Ata(0x0)/HD(1,MBR,0xBE1AFDFA,0x3F,0xFBFC1)
     BLK0: Alias(s):
          PciRoot(0x0)/Pci(0x1,0x1)/Ata(0x0)
     BLK2: Alias(s):
          PciRoot(0x0)/Pci(0x1,0x1)/Ata(0x0)
Press ESC in 3 seconds to skip startup.nsh or any other key to continue.
```

可以看到，對應表（mapping table）中多了幾列新的項目。我們的應用程式就在 `FS0` 底下。接著掛載（`mount`）這個檔案系統，並執行我們的應用程式：
```
Shell> fs0:
FS0:\> SimplestApp.efi
FS0:\>
```
