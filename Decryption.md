To decrypt text, use function `decryptText()` from `<why2/decrypter.h>`. Make sure you've [installed WHY2](https://github.com/ENGO150/WHY2/wiki/Installation)!

<br>

## First variant:
```c
#include <why2/decrypter.h>

char *yourText = decryptText("132.-67.9406.-79.56.8404.126.-97", "tzXlZGxkhfYOvRthqokDrmGFyDMylgmeIlrJTpVAwuqrLjABXM");
```
The first arg (*132.-67.9406.-79.56.8404.126.-97*) is the text, you want decrypt. The second arg is Your key, that was be used for encryption.