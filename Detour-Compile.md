http://www.gremwell.com/windows-detours-library-for-the-people

* Download and install MS Visual Studio Express 2010 (http://www.microsoft.com/express/Downloads/)
* Download and install Detours library (http://research.microsoft.com/en-us/projects/detours/)
* Build Detours library. In cmd.exe (on Windows 7 it has to be running as an administrator):
- "\Program Files\Microsoft Visual Studio 10.0\VC\vcvarsall.bat"
- cd "\Program Files\Microsoft Research\Detours Express 2.1"
- nmake
+ it will build libraries and sample programs and places it
under lib\ and bin\ directory
+ on my PC it fails to finish for some reason, but after it
builds lib\ and bin\withdll.exe, so it is ok

Creating project to use with Detours lib:

* In Visual Studio create a Win32 DLL project
* Add paths to Detours library: Project properties / Configuration properties
- C/C++ / Additional Include Directories: add \Program Files\Microsoft Research\Detours Express 2.1\include
- Linker / Additional Library Directories: add \Program Files\Microsoft Research\Detours Express 2.1\lib
* Create source code:
- Copy the content of sample\simple\simple.cpp into dllmain.cpp
- Add two lines to ddlmain.cpp
+ #pragma comment(lib, "detours.lib")
+ #pragma comment(lib, "detoured.lib")
- Customize the remaining code as you need