[[program_selector.png|float|align=right]]

1. Download the newest PAWN_APP.HEX from https://github.com/PetteriAimonen/QuadPawn/downloads
2. Install it to the DSO Quad: go to the bootloader by holding down button 1 while turning on the power, and then copy the file to the USB disc.
3. Reboot while holding down button 4. You should see the empty program selector screen.
4. [Find some applications](https://github.com/PetteriAimonen/QuadPawn/wiki) and copy them to the USB disc. Press **Refresh** to see them and **Run** to start them.

## Hidden key combinations
There are two "hidden" key combinations in the runtime:
1. Holding down button 4 for 3 seconds will abort the current program and show debug information.
2. Holding down buttons 3 and 4 together for 3 seconds will save a screenshot as 'SSHOTxxx.BMP'. It will beep when the screenshot is saved. Note that this is not recommended for regular usage, instead applications should have their own menu item for saving bitmaps if appropriate.

## Compiling Pawn programs (Linux)

1. Make a clone of the git repository:
`git clone git://github.com/PetteriAimonen/QuadPawn.git`
2. Go to the **Programs** subfolder and rebuild everything to see if it works:
`make clean all`

## Compiling Pawn programs (Windows)

1. Make a clone of the git repository, or download it as a zip file and extract it somewhere.
2. Install the Pawn IDE: http://www.compuphase.com/pawn/pawn-4.0.4548.exe
3. Start the Pawn IDE (Quincy) from start menu.
4. Go to Tools -> Options and set the following:
  * **Include path:** empty
  * **Compiler path:** ....\QuadPawn\Compiler\bin
  * **Debug info:** Symbolic debugging (optional, makes for better crash messages)
  * **Instruction set:** Suplemental (optional, generates smaller code than 'Core')
  * **Overlay code generation:** On (optional, allows larger programs)
5. Open some .pawn file from the Programs folder and try Build -> Compile.