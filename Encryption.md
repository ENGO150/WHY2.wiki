if you want to get the code directly, jump to [complete tutorial](#complete-tutorial)...*

To encrypt text, use function `encryptText()` from `<why2/encrypter.h>`. Make sure you've [installed WHY2](https://github.com/ENGO150/WHY2/wiki/Installation)!
<br>
Functions mentioned above requires three parameters (text, key and [flags](#flags)) and returns `outputFlags` typedef. 
<br>
*btw you can use <why2.h> (as mentioned in [complete tutorial](#complete-tutorial)) and you will not have to deal with more header files*

<br>

## Flags
First, you have to create a `inputFlags` typedef, which is defined in `<why2/flags.h>`.
```c
#include <why2/flags.h>

inputFlags flags =
{
    0, //This is boolean to skip checking for latest version.
    0 //This is boolean to prevent WHY2 core printing.
};
```
Then you can start [encrypting](#encrypting).

<br>

## Encrypting
```c
#include <why2/encrypter.h>

outputFlags yourText = encryptText("Put here text, you want encrypt...", NULL, flags);
```
The first arg (*Put here text, you want encrypt...*) is the text, you want encrypt. The second arg is in this example NULL, so WHY2 will automatically generate 50 characters key, that will be used (and printed out). You can also use your own key. The third arg is the flags, which you can [see above](#flags).

## Deallocation
Do not forget to deallocate outputFlags!
```c
#include <why2/misc.h>

deallocateOutput(yourText);
```

## Complete tutorial
```c
#include <why2.h>

int main(void)
{
    inputFlags flags =
    {
        0,
        0
    };

    outputFlags encrypted = encryptText("Some text", NULL, flags);
    printf("%s\n", encrypted.outputText);

    deallocateOutput(encrypted);
    return 0;
}
```