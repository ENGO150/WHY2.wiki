It's almost same as [encryption](https://github.com/ENGO150/WHY2/wiki/Encryption) but you have to use function `decryptText()` instead of `encryptText()` (and <why2/decrypter.h> instead of <why2/encrypter.h>).
<br>
I will show only [complete tutorial](#complete-tutorial) - you can find everything else in [encrypter page](https://github.com/ENGO150/WHY2/wiki/Encryption).

<br>

## Complete tutorial:
```c
#include <why2.h>

int main(void)
{
    inputFlags flags =
    {
        0,
        0
    };

    outputFlags decrypted = decryptText("132.-67.9406.-79.56.8404.126.-97", "tzXlZGxkhfYOvRthqokDrmGFyDMylgmeIlrJTpVAwuqrLjABXM", flags);
    printf("%s\n", decrypted.outputText);

    deallocateOutput(encrypted);
    return 0;
}


```
The first arg (*132.-67.9406.-79.56.8404.126.-97*) is the text, you want decrypt. The second arg is Your key, that was be used for encryption. The third arg is the flags, which you can [see here](https://github.com/ENGO150/WHY2/wiki/Encryption#flags).