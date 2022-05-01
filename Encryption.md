To encrypt text, use function `encryptText()` from `<why2/encrypter.h>`. Make sure you've [installed WHY2](https://github.com/ENGO150/WHY2/wiki/Installation)!

<br>

## First variant:
```c
#include <why2/encrypter.h>

char *yourText = encryptText("Put here text, you want encrypt...", NULL);
```
The first arg (*Put here text, you want encrypt...*) is the text, you want encrypt. The second arg is in this example NULL, so WHY2 will automatically generate 50 characters key, that will be used (and printed out). Best way is to generate some key yourself and use [second variant](#second-variant)

## Second variant:
```c
#include <why2/encrypter.h>

char *yourText = encryptText("Put here text, you want encrypt...", "tzXlZGxkhfYOvRthqokDrmGFyDMylgmeIlrJTpVAwuqrLjABXM");
```
This is almost same as [first variant](#first-variant) but second arg is key that will be used for encryption. 

<br>

Btw the output of [second variant](#second-variant) will be:
`158.-83.9388.-14.57.8419.113.-98.10576.-103.67.9202.84.-78.12032.-130.113.11760.143.-165.12329.-72.25.8438.88.-119.9218.-101.90.11115.94.-18.7838.-52`