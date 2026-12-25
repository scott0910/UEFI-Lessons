In this lesson we keep working on our 'Hello World' app.

這一課我們繼續改進「Hello World」應用程式。

It is kinda tedious to write such a long string for a simple printf:

只是想做個簡單的 printf，卻要寫這麼長一串，實在有點繁瑣：
```
  SystemTable->ConOut->OutputString(SystemTable->ConOut, L"Hello World!\n");
```

So let's try to simplify it.

所以來試著簡化它。

First in UEFI/edk2 you would be using a lot this `SystemTable` pointer as well as its filed `SystemTable->BootServices` and another main function parameter `ImageHandle`.

首先，在 UEFI/edk2 中，你會很常用到 `SystemTable` 指標、它的欄位 `SystemTable->BootServices`，以及主函式的另一個參數 `ImageHandle`。

So simplify access to these variables edk2 library create global defines for them gST, gBS, gImageHandle.

為了方便存取這些變數，edk2 函式庫為它們建立了對應的全域變數：gST、gBS、gImageHandle。

You could look at the source of the UefiBootServicesTableLib.c:

可以看看 UefiBootServicesTableLib.c 的原始碼：

https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiBootServicesTableLib/UefiBootServicesTableLib.c

https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/UefiBootServicesTableLib.h

```
EFI_HANDLE         gImageHandle = NULL;
EFI_SYSTEM_TABLE   *gST         = NULL;
EFI_BOOT_SERVICES  *gBS         = NULL;

EFI_STATUS
EFIAPI
UefiBootServicesTableLibConstructor (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  //
  // Cache the Image Handle
  //
  gImageHandle = ImageHandle;
  ASSERT (gImageHandle != NULL);

  //
  // Cache pointer to the EFI System Table
  //
  gST = SystemTable;
  ASSERT (gST != NULL);

  //
  // Cache pointer to the EFI Boot Services Table
  //
  gBS = SystemTable->BootServices;
  ASSERT (gBS != NULL);

  return EFI_SUCCESS;
}
```

Let's try to use them in our function:

試著在我們的函式中使用它們：

```
gST->ConOut->OutputString(gST->ConOut, L"Hello again!\n");
```

And try to recompile:

然後試著重新編譯：
```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --module=UefiLessonsPkg/HelloWorld/HelloWorld.inf \
        --arch=X64 \
        --buildtarget=RELEASE --tagname=GCC5
```

Unfortunately this will not compile:

可惜這樣無法編譯：
```
/home/kostr/edk2/UefiLessonsPkg/HelloWorld/HelloWorld.c: In function ‘UefiMain’:
/home/kostr/edk2/UefiLessonsPkg/HelloWorld/HelloWorld.c:12:3: error: ‘gST’ undeclared (first use in this function)
   12 |   gST->ConOut->OutputString(gST->ConOut, L"Hello again!\n");
      |   ^~~
```

This error message is familiar, we'are missing some `#include` in our file, so let's add it:

這個錯誤訊息很眼熟：檔案中少了某個 `#include`。把它加上去：
```
#include <Library/UefiBootServicesTableLib.h>
```

This library is already included in our *.dsc file, so we are good to go:

這個函式庫已經列在我們的 *.dsc 檔案中，所以不必再做其他修改：
```
[LibraryClasses]
  ...
  UefiBootServicesTableLib|MdePkg/Library/UefiBootServicesTableLib/UefiBootServicesTableLib.inf
  ...
```

Our source code file at this point is:

此時，我們的原始碼檔案如下：
```
// for gBS
#include <Library/UefiBootServicesTableLib.h>

EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  SystemTable->ConOut->OutputString(SystemTable->ConOut, L"Hello World!\n");
  gST->ConOut->OutputString(gST->ConOut, L"Hello again!\n");
  return EFI_SUCCESS;
}
```

Test for the successful compilation:

測試是否能成功編譯：
```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --module=UefiLessonsPkg/HelloWorld/HelloWorld.inf \
        --arch=X64 \
        --buildtarget=RELEASE --tagname=GCC5
```

In the case of printf we can simplify things even more. Print is such a common function, that there is a library function for it in edk2. Add this to our file:

以 printf 來說，還可以再進一步簡化。列印是非常常用的功能，所以 edk2 中有專門的函式庫函式。把這行加入檔案：
```
Print(L"Bye!\n");
```

If we try to recompile we would get error message about missing `#include` once again:

如果試著重新編譯，會再次看到缺少 `#include` 的錯誤訊息：
```
/home/kostr/tiano/edk2/UefiLessonsPkg/HelloWorld/HelloWorld.c: In function ‘UefiMain’:
/home/kostr/tiano/edk2/UefiLessonsPkg/HelloWorld/HelloWorld.c:13:3: error: implicit declaration of function ‘Print’ [-Werror=implicit-function-declaration]
   13 |   Print(L"Bye!\n");
      |   ^~~~~
```

In this case header and source file for the `Print` function are:

`Print` 函式的標頭檔與原始檔分別是：

- https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/UefiLib.h
- https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiLib/UefiLibPrint.c

So let's include `UefiLib.h` in our file:

所以在檔案中引入 `UefiLib.h`：
```
#include <Library/UefiLib.h>
```
And try to recompile.

然後試著重新編譯：
```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --module=UefiLessonsPkg/HelloWorld/HelloWorld.inf \
        --arch=X64 \
        --buildtarget=RELEASE --tagname=GCC5
```

Build would fail with a message:

建置會失敗，並出現以下訊息：
```
/home/kostr/edk2/MdePkg/Library/BasePrintLib/PrintLibInternal.c:821: undefined reference to `Print'
collect2: error: ld returned 1 exit status
make: *** [GNUmakefile:307: /home/kostr/edk2/Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HelloWorld/HelloWorld/DEBUG/HelloWorld.dll] Error 1
```

Compilation step was successful, but the linker have failed. This usually means that *.h file was in place, but the actual library wasn't linked.

編譯步驟成功了，但連結器（linker）失敗了。這通常表示 *.h 檔已經就緒，但實際的函式庫沒有被連結進來。

```
$ grep UefiLib -r ./ --include=*.inf | grep LIBRARY_CLASS
./MdePkg/Library/UefiLib/UefiLib.inf:  LIBRARY_CLASS                  = UefiLib|DXE_CORE DXE_DRIVER DXE_RUNTIME_DRIVER DXE_SMM_DRIVER UEFI_APPLICATION UEFI_DRIVER SMM_CORE
```

Add this to our `UefiLessonsPkg/UefiLessonsPkg.dsc` file:

把這行加入 `UefiLessonsPkg/UefiLessonsPkg.dsc` 檔案：
```
[LibraryClasses]
  ...
+ UefiLib|MdePkg/Library/UefiLib/UefiLib.inf
```
And this string to our `UefiLessonsPkg/HelloWorld/HelloWorld.inf` file:

再把這行加入 `UefiLessonsPkg/HelloWorld/HelloWorld.inf` 檔案：
```
[LibraryClasses]
  UefiApplicationEntryPoint
+ UefiLib
```

If we try to build, we will get `Failed` once again:

如果試著建置，會再次得到 `Failed`：
```
/home/kostr/edk2/UefiLessonsPkg/UefiLessonsPkg.dsc(...): error 4000: Instance of library class [MemoryAllocationLib] is not found
        in [/home/kostr/edk2/MdePkg/Library/UefiLib/UefiLib.inf] [X64]
        consumed by module [/home/kostr/edk2/UefiLessonsPkg/HelloWorld/HelloWorld.inf]
```

Try to find it:

試著找出它：
```
$ grep MemoryAllocationLib -r ./ --include=*.inf | grep LIBRARY_CLASS | grep MdePkg
./MdePkg/Library/PeiMemoryAllocationLib/PeiMemoryAllocationLib.inf:  LIBRARY_CLASS                  = MemoryAllocationLib|PEIM PEI_CORE SEC
./MdePkg/Library/SmmMemoryAllocationLib/SmmMemoryAllocationLib.inf:  LIBRARY_CLASS                  = MemoryAllocationLib|DXE_SMM_DRIVER
./MdePkg/Library/UefiMemoryAllocationLib/UefiMemoryAllocationLib.inf:  LIBRARY_CLASS                  = MemoryAllocationLib|DXE_DRIVER DXE_RUNTIME_DRIVER DXE_SMM_DRIVER UEFI_APPLICATION UEFI_DRIVER
```

Add this to our *.dsc file:

把這行加入 *.dsc 檔案：
```
[LibraryClasses]
  ...
+ MemoryAllocationLib|MdePkg/Library/UefiMemoryAllocationLib/UefiMemoryAllocationLib.inf
```

After that we would get another build failure with the similar message. So we need to repeat this process of finding right library. In the end we would need to add two more libraries:  

之後建置還會再次失敗，並出現類似的訊息，所以需要重複這個尋找正確函式庫的過程。最後還需要再加入兩個函式庫：
```
[LibraryClasses]
  ...
+ DevicePathLib|MdePkg/Library/UefiDevicePathLib/UefiDevicePathLib.inf
+ UefiRuntimeServicesTableLib|MdePkg/Library/UefiRuntimeServicesTableLib/UefiRuntimeServicesTableLib.inf
```

After that finally build would finish successfully.

完成之後，建置終於會順利成功。

Test it:

測試一下：
```
cp Build/UefiLessonsPkg/RELEASE_GCC5/X64/HelloWorld.efi ~/UEFI_disk/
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
Press ESC in 1 seconds to skip startup.nsh or any other key to continue.
Shell> fs0:
FS0:\> HelloWorld.efi
Hello World!
Hello again!
Bye!
FS0:\>
```
