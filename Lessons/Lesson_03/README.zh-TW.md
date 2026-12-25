Finally we are ready to write our "Hello World" app.

終於可以來寫我們的「Hello World」應用程式了。

First we create a new edk2 module in our package directory similar to the our `SimplestApp` module:

首先，比照 `SimplestApp` 模組，在套件目錄中建立一個新的 edk2 模組：
```
$ mkdir UefiLessonsPkg/HelloWorld
$ vi UefiLessonsPkg/HelloWorld/HelloWorld.inf
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = HelloWorld
  FILE_GUID                      = 2e55fa38-f148-42d3-af90-1be247323e30
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = UefiMain

[Sources]
  HelloWorld.c

[Packages]
  MdePkg/MdePkg.dec

[LibraryClasses]
  UefiApplicationEntryPoint
```
Don't forget to add our newly created app to the `Components` section of the package DSC file

別忘了把新建立的應用程式加入套件 DSC 檔的 `Components` 區段：
```
[Components]
  UefiLessonsPkg/SimplestApp/SimplestApp.inf
+ UefiLessonsPkg/HelloWorld/HelloWorld.inf
```
Next we need to write the source code file. Let's remember the code for our SimplestApp:

接下來要撰寫原始碼檔案。先回顧一下 SimplestApp 的程式碼：
```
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
To print something to the console ("Hello World" message in our case) we need to use services from the `EFI_SYSTEM_TABLE` that is passed to the entry point of our app.

要在主控台（console）印出內容（在這裡是「Hello World」訊息），需要使用 `EFI_SYSTEM_TABLE` 提供的服務，這個表會傳入應用程式的進入點。

The description of the `EFI_SYSTEM_TABLE` can be found in the UEFI specification (https://uefi.org/sites/default/files/resources/UEFI_Spec_2_8_final.pdf).

`EFI_SYSTEM_TABLE` 的說明可以在 UEFI 規格書中找到（<https://uefi.org/sites/default/files/resources/UEFI_Spec_2_8_final.pdf>）。

EFI_SYSTEM_TABLE is a struct that was populated by the UEFI firmware and contains pointers to the runtime and boot services tables.

EFI_SYSTEM_TABLE 是由 UEFI 韌體填入內容的結構，其中包含指向執行期服務（runtime services）表與開機服務（boot services）表的指標。
```
typedef struct {
 EFI_TABLE_HEADER Hdr;
 CHAR16 *FirmwareVendor;
 UINT32 FirmwareRevision;
 EFI_HANDLE ConsoleInHandle;
 EFI_SIMPLE_TEXT_INPUT_PROTOCOL *ConIn;
 EFI_HANDLE ConsoleOutHandle;
 EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL *ConOut;
 EFI_HANDLE StandardErrorHandle;
 EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL *StdErr;
 EFI_RUNTIME_SERVICES *RuntimeServices;
 EFI_BOOT_SERVICES *BootServices;
 UINTN NumberOfTableEntries;
 EFI_CONFIGURATION_TABLE *ConfigurationTable;
} EFI_SYSTEM_TABLE;
```
We are interested in the `ConOut` field. `ConOut` is abbreviaton for "Console Output" and according to the UEFI spec it is a pointer to the `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` interface that is associated with `ConsoleOutHandle`.

我們關注的是 `ConOut` 欄位。`ConOut` 是「Console Output」（主控台輸出）的縮寫。根據 UEFI 規格，它是一個指向 `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` 介面的指標，而該介面與 `ConsoleOutHandle` 相關聯。

If we keep digging into UEFI spec we can find description of the `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL`.
According to the spec `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` defines the minimum requirements for a text-based ConsoleOut device.

繼續深入 UEFI 規格，可以找到 `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` 的說明。
根據規格，`EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` 定義了文字型 ConsoleOut 裝置的最低需求。

As everything in UEFI it has GUID:

和 UEFI 中的所有東西一樣，它也有 GUID：
```
#define EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL_GUID \
 {0x387477c2,0x69c7,0x11d2,\
 {0x8e,0x39,0x00,0xa0,0xc9,0x69,0x72,0x3b}}
```

And the interface description is:

而介面的描述如下：
```
typedef struct _EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL {
 EFI_TEXT_RESET Reset;
 EFI_TEXT_STRING OutputString;
 EFI_TEXT_TEST_STRING TestString;
 EFI_TEXT_QUERY_MODE QueryMode;
 EFI_TEXT_SET_MODE SetMode;
 EFI_TEXT_SET_ATTRIBUTE SetAttribute;
 EFI_TEXT_CLEAR_SCREEN ClearScreen;
 EFI_TEXT_SET_CURSOR_POSITION SetCursorPosition;
 EFI_TEXT_ENABLE_CURSOR EnableCursor;
 SIMPLE_TEXT_OUTPUT_MODE *Mode;
} EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL;
```
Right now we are interested in a `OutputString` method:

目前我們關注的是 `OutputString` 方法：
```
OutputString     Displays the string on the device at the current cursor location.
```
This is what we need. Let's look at the function description:

這正是我們需要的。來看看這個函式的說明：
```
EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL.OutputString()

Summary
Writes a string to the output device.

Prototype
typedef
EFI_STATUS
(EFIAPI *EFI_TEXT_STRING) (
 IN EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL *This,
 IN CHAR16 *String
 );

Parameters
This    A pointer to the EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL instance.
String  The Null-terminated string to be displayed on the output device(s).
```

In edk2 `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` is defined in the header file:
https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/SimpleTextOut.h

在 edk2 中，`EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` 定義於這個標頭檔：
<https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/SimpleTextOut.h>


With all this knowledge we can write our source code file `UefiLessonsPkg/HelloWorld/HelloWorld.c`:

有了這些知識，就可以撰寫原始碼檔案 `UefiLessonsPkg/HelloWorld/HelloWorld.c` 了：
```
EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  SystemTable->ConOut->OutputString(SystemTable->ConOut, L"Hello World!\n");
  return EFI_SUCCESS;
}
```

The `L""` signifies that the string is composed from CHAR16 symbols, as was required in spec.

`L""` 表示這個字串由 CHAR16 字元組成，這是規格的要求。

As for `CHAR16` - UEFI uses special names like these for simple types. It is a proxy for a different type realization in different processor architectures.
When we compile our code code for X64, our realization would be picked from a file https://github.com/tianocore/edk2/blob/master/MdePkg/Include/X64/ProcessorBind.h:

至於 `CHAR16`，UEFI 會為簡單型別使用這類特別的名稱。它是一層中介，讓不同的處理器架構可以對應到不同的型別實作。
為 X64 編譯程式碼時，會採用這個檔案中的實作 <https://github.com/tianocore/edk2/blob/master/MdePkg/Include/X64/ProcessorBind.h>：
```
typedef unsigned short      CHAR16;
```
For example RISCV would define it like this (https://github.com/tianocore/edk2/blob/master/MdePkg/Include/RiscV64/ProcessorBind.h):

又例如 RISCV 的定義是這樣（<https://github.com/tianocore/edk2/blob/master/MdePkg/Include/RiscV64/ProcessorBind.h>）：
```
typedef unsigned short      CHAR16  __attribute__ ((aligned (2)));
```

All the simple types for X64:

X64 的所有簡單型別如下：
```
  ///
  /// 8-byte unsigned value
  ///
  typedef unsigned long long  UINT64;
  ///
  /// 8-byte signed value
  ///
  typedef long long           INT64;
  ///
  /// 4-byte unsigned value
  ///
  typedef unsigned int        UINT32;
  ///
  /// 4-byte signed value
  ///
  typedef int                 INT32;
  ///
  /// 2-byte unsigned value
  ///
  typedef unsigned short      UINT16;
  ///
  /// 2-byte Character.  Unless otherwise specified all strings are stored in the
  /// UTF-16 encoding format as defined by Unicode 2.1 and ISO/IEC 10646 standards.
  ///
  typedef unsigned short      CHAR16;
  ///
  /// 2-byte signed value
  ///
  typedef short               INT16;
  ///
  /// Logical Boolean.  1-byte value containing 0 for FALSE or a 1 for TRUE.  Other
  /// values are undefined.
  ///
  typedef unsigned char       BOOLEAN;
  ///
  /// 1-byte unsigned value
  ///
  typedef unsigned char       UINT8;
  ///
  /// 1-byte Character
  ///
  typedef char                CHAR8;
  ///
  /// 1-byte signed value
  ///
  typedef signed char         INT8;
```


Let's finally compile our edk2 module:

終於可以編譯我們的 edk2 模組了：
```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --module=UefiLessonsPkg/HelloWorld/HelloWorld.inf \
        --arch=X64 \
        --buildtarget=RELEASE --tagname=GCC5
```

Copy the app to our `UEFI_disk` folder and run OVMF:

把應用程式複製到 `UEFI_disk` 資料夾，並執行 OVMF：
```
$ cp Build/UefiLessonsPkg/RELEASE_GCC5/X64/HelloWorld.efi ~/UEFI_disk/
$ qemu-system-x86_64 -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC5/FV/OVMF.fd \
                     -drive format=raw,file=fat:rw:~/UEFI_disk \
                     -nographic \
                     -net none
```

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
Press ESC in 4 seconds to skip startup.nsh or any other key to continue.
Shell> fs0:
FS0:\> HelloWorld.efi
Hello World!
FS0:\>
```
