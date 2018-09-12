Install Mingw on windows

You can download the MinGW Installation Manager (mingw-get)

Select packages:
- mingw-developer-tool-kit-bin
- mingw32-base-bin
- mingw32-gcc-g++
- msys-base-bin

Add the C:\MinGW\bin folder to your Windows Path variable

Right-click on Computer in the window explorer and select Properties
Click on "Advanced System Settings", choose the Advanced tab,
then click Environment Variables

Go to folder C:\MinGW\msys\1.0
Execute msys file

msys should open a console

Go to dbfsak folder

run command: Make 