To build WHY2, you'll have to run [makefile](https://github.com/ENGO150/WHY2/blob/stable/Makefile)...

<br>

- *Main* Rules:
  - [Installing](#install) <= You will need this the most
  - [Testing](#test)
  - [Cleaning](#clean)
- [Other Rules](https://gist.githubusercontent.com/ENGO150/7645558e4675c5a0931206ce646f31f7/raw/3f5b938ef4ed6d6c8a08d5b01dfd2c9ad1e3d258/...)

# Install
You can run this by `make install` BUT some actions of this **will require** root privilegies. If you're not root, correct usage is:
<br>
`sudo make install`

<br>

'Install' rule will install WHY2-core (header files and library itself), build [WHY2-app](https://github.com/ENGO150/WHY2/blob/stable/src/app/main.c) and install it and [clean created junk](#clean).

# Test
To build WHY2-test, run this:
<br>
`make testCore` for why2-core test<br>
`make testLogger` for why2-logger test

<br>

The compiled program will be in `out/` folder (as `why2-test`). Once executed, 2 scenarios are possible:
- 'Test successful!' (yay)
- '[Test failed!](#failed)'

<br>

### Failed
This means something's messed up with your system (or WHY2, but that shouldn't happen).
<br>
There's simple code (in `src/lib/test/main.c`), which takes text stored in variable TEST_TEXT, encrypts it with TEST_KEY and then decrypts with TEST_KEY, again. If **final** output doesn't match TEST_TEXT, 'Test failed!' is printed out. 
<br>
*If it's repeated several times, dm me ([ENGO_150#1322](https://discord.com/users/634385503956893737)) on discord.*

*WHY2-test is always compiled with debug flag, so it's ready for any debugging*

# Clean
This rule is pretty self-explanatory => it removes any unused files in WHY2 folder. Usage:
<br>
`make clean`