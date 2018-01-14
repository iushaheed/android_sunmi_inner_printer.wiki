According to the documentations:

There is a permanent equipment named “InnerPrinter”  in Bluetooth equipment list of V1, which has already been matched . It is a virtual Bluetooth equipment and actually it is build-in. However it can be taking as a normal Bluetooth equipment by using ESC/POS protocol. The purpose is to allow developer who has already developed APP for Bluetooth printer to implement the equipment easily.

Some of which belong to special instructions sunmi custom instructions such as:

openDrawer : 
byte［5］：0x10 0x14 0x00 0x00 0x00
cutpaper(all cut) :
byte［4］：0x1d 0x56 0x42 0x00
cutpaper(keep a little at left that don't cut) :
byte［4］：0x1d 0x56 0x41 0x00

Usage: The step to use  “InnerPrinter” virtual printer :

1.Connect 'InnerPrinter'
2.Convert command and content into bytes
3.Send the bytes to InnerPrinter
4.Driver will printer the content
