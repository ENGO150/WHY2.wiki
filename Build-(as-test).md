You'll need to run '[configure.sh](https://github.com/ENGO150/WHY2/wiki/Configure)' & '**[build.sh](https://github.com/ENGO150/WHY2/wiki/Build)**' with test flag to compile WHY2's test:
<br>
`./build test`

The compiled program will be in `out/` folder (as `why2`). Once started, 2 scenarios are possible:
- 'Test successful!'
- '[Test failed!](#failed)'

*btw you can run the output with flag 'skipCheck' to skip checking active version*

<br>

## Failed
This means something's messed up with your system (or WHY2, but that shouldn't happen).
<br>
There's simple code (in `src/test/main.c`), which takes text stored in variable TEST_TEXT, encrypts it with TEST_KEY and then decrypts with TEST_KEY, again. If **final** output doesn't match TEST_TEXT, 'Test failed!' is printed out. 
<br>
*If it's repeated several times, join [our discord](https://dsc.gg/endev) and message me (ENGO_150#1322) or any other developer.*

<br>

*The flag can be used with 'debug' flag together so output is ready for [GDB](https://www.sourceware.org/gdb/)...*