# WHY2 Logger
[Logger](https://github.com/ENGO150/WHY2/tree/stable/src/logger) is another WHY2-based lib.

Basic Info:
- Every logger header file is located in `include/logger`, however you can include `why2.h` and you'll be good to go
- Logger installation is already included in WHY2-core install
- When building, use `-lwhy2-logger`
- idk

<br>

## Example:
```c
#include <why2.h>

#include <stdlib.h>

int main(void)
{
    //VARIABLES
    logFile logger = initLogger("./logs"); //INITIALIZE LOGGER FILE
    char *usedKey = malloc(50 + 1);

    //GENERATE KEY
    generateKey(usedKey, getKeyLength());

    //FLAGS
    logFlags flags =
    {
        usedKey
    };

    //SET FLAGS
    setLogFlags(flags);

    writeLog(logger.file, "Hey"); //WRITE

    //DEALLOCATION
    free(usedKey);
    deallocateLogger(logger);
    return 0;
}
```

We included `why2.h`, but ofc you can use `why2/logger/logger.h`, `why2/logger/flags.h` and `why2/misc.h`... Next we initialized our logFile. The `initLogger` function takes one parameter - directory where to store logs (if the directory doesn't exist, it will be automatically created). Next we generated key, added it into logFlags and set using `setLogFlags`, BUT this is completely optional. If you didn't pass any key, logger won't encrypt the text. After that, we wrote `Hey` into newest log file using `writeLog`. Then we just deallocated stuff. If you want more info about code above, fuck you. Just kidding, you can [DM me on discord](https://dsc.gg/endev).

<br>

*If you don't use discord or anything, seriously - fuck you.*