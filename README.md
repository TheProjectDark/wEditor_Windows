wEditor is a free open-soucre cross-platfrom project written with C++ using wxWidgets framework. This is a hobby pet-project.
This is the version for Windows (x86-64) and supports Windows 10 and Windows 11.

Tou buid this code you need first to build wxWidgets framework, than in Visual Studio project properties you need to configure your project for x64 platform.
In Configuration Properties -> General the Configuration Type must be:
Application (.exe)

In C/C++ -> General you need to add "Additional Include Directories" where must be:
[yor wxWidgets directory name]\include\msvc
[yor wxWidgets directory name]\include

And in Linker -> General Additional Library Directories must be:
[yor wxWidgets directory name]\lib\vc_x64_lib

If you want to be able to run the app on others PC's your folder with .exe-file must contain following dll's:
msvcp140.dll
ucrtbase.dll
vcruntime140.dll
vcruntime140_1.dll
