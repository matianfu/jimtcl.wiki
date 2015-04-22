Welcome to the jimtcl wiki!

Use this command to build minimal configuratoin:

`./configure --disable-lineedit --disable-references --disable-docs --without-ext="default"`

Use `./configure --help` to get help

edit jimautoconf.h file to disable all `HAVE_*` except `HAVE_STDLIB_H`

jim-tcl just partly use autotools. it does NOT use autoconf, instead it use autosetup, see

http://msteveb.github.io/autosetup/user/