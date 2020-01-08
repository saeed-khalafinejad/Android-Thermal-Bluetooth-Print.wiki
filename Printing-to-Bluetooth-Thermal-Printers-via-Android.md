# Description

This app demonstrates how you can print from an Android device to portable Bluetooth thermal printers.
The library for printing is located at the `org.kasabeh.androidprint.lib` package. You can easily reuse the 
package in your own project. Some notes about the project:

* The app should work with all ESC/POS commands friendly printers.
* Based on the implementation the app should support almost all Bluetooth printers.
* We have tested the app on Bixolon, Woosim, Sewoo, Baby and Rongta printers.
* Besides English characters, the app also supports Farsi/Arabic characters.
* For other languages, based on the font installed on the device, you may need to implement your owner character mapper.

# How to Print

First, implement the `IPrintToPrinter` interface:

    public class TestPrinter implements IPrintToPrinter {
        ...
        @Override
        public void printContent(WoosimPrnMng prnMng) {
            prnMng.printStr("Header", 2, WoosimCmd.ALIGN_CENTER);
            prnMng.printStr("1-First line", 1, WoosimCmd.ALIGN_LEFT);
            prnMng.printStr("2-Second line", 1, WoosimCmd.ALIGN_LEFT);
            prnMng.printNewLine();
            prnMng.printStr("Footer",1, WoosimCmd.ALIGN_CENTER);
        }
        ...
    }

Then, instantiate the print manager class to make the Bluetooth connection and to issue the print command:

    ...
    IPrintToPrinter testPrinter = new TestPrinter(this);
    //The below command makes a connection to the printer and after successful connection issue the print command.
    mPrnMng = printerFactory.createPrnMng(this, blutoothAddr, testPrinter);
    ...

