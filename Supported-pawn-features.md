The pawn interpreter is built with support for the following features:

* Code overlays.
* Optimization levels -O0 to -O2 (-O3 is not supported).
* Code either in main() function or callbacks to @idle() and @button() functions.
* Crash messages, which take advantage of debugging information.
* 32 kiB of RAM available for scripts .