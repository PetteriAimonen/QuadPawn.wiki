The pawn interpreter is built with support for the following features:

* Code overlays (kind of like swap, allows larger programs than can fit in RAM at once).
* Optimization levels -O0 to -O2 (-O3 is not supported).
* Code either in main() function or callbacks to @idle() and @button() functions.
* Crash messages, which take advantage of debugging information.
* 32 kiB of RAM available for scripts.
* Fixed point math using [libfixmath](http://code.google.com/p/libfixmath/)

The following features would be nice to have, but are not yet implemented:

* Pawn debugging through serial connection.
* Dynamic loading of custom C extension modules.