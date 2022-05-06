It's almost same as [encryption](https://github.com/ENGO150/WHY2/wiki/Encryption) but you have to use function `decryptText()` instead of `encryptText()`.

<br>

## Decrypting:
```c
#include <why2/decrypter.h>

outputFlags yourText = decryptText("132.-67.9406.-79.56.8404.126.-97", "tzXlZGxkhfYOvRthqokDrmGFyDMylgmeIlrJTpVAwuqrLjABXM", flags);
```
The first arg (*132.-67.9406.-79.56.8404.126.-97*) is the text, you want decrypt. The second arg is Your key, that was be used for encryption. The third arg is the flags, which you can [see here](https://github.com/ENGO150/WHY2/wiki/Encryption#flags).