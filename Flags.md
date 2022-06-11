'flags.h' is a header file located in the '[include/](https://github.com/ENGO150/WHY2/tree/stable/include)' directory.
<br>
All variables/consts are explained in this file.

<br>

If you are here for [inputFlags](#inputFlags) and [outputFlags](#outputFlags):

## inputFlags
This typedef takes two args: `skipCheck` & `noOutput`.

<br>

`noCheck` skips checking for active version
<br>
`noOutput`... uhm.... Prevents from any output lol
<br>
`noUpdate` prevents from auto-updating (you don't say)

<br>

You can also use function `noFlags()` to use default values. (Pass this as 3rd parameter of WHY2 function)

## outputFlags
This typedef takes also two args: `outputText` & `usedKey`

<br>

`outputText` is output of WHY2 => encrypted/decrypted text
<br>
`usedKey` is key used for encryption (no shit)
<br>
`elapsedTime` is time spent on encryption/decryption
<br>
`unusedKeySize` represents how many chars of your key are unused