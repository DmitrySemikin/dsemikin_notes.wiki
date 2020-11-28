# Build VTK 9.0.1 on Windows MSVS2019 v16 with Qt5 #

Prerequisites:

 - MSVS2019 (v16)
 - CMake (I used latest at the moment 3.19)

Download VTK sources. Unzip.

Next to it create directory for build and target directory for installation (I prefer not to use "C:\Program Files", which is the default valud).
Note, that with MSVS build toolchain one can build both: Debug and Release configurations in the same build directory (unline make or jinja, which require separate buld directories for each configuration).

Start CMake-Gui.

Spcify source directory and build directory.

Press "Configure". Select MSVS-2019, x64. Wait until finished. Bunch of variables will be shown.

Change "CMAKE_INSGTALL_PREFIX" to whatever target installation directory you like.

"VTK_GROUP_ENABLE_QT" => Yes

"CMAKE_PREFIX_PATH" => Installation dir of Qt5 (In my case it was default: "C:/Qt/5.15.2/msvc2019_64")

Press "Configure" again. It should complete without errors.

Then press "Generate".

Then open MSVS Command Line for Native x64 Development.

CD to build directory (one created earlier and then used in cmake-gui).

Note, that with MSVS build toolchain one can build both: Debug and Release configurations in the same build directory (unline make or jinja, which require separate buld directories for each configuration).

Execute to build debug and release configurations:

```
msbuild VTK.sln /t:BUILD_ALL /p:Configuration="Debug" /m
msbuild VTK.sln /t:BUILD_ALL /p:Configuration="Release" /m
```

To install debug and release configurations:

```
msbuild VTK.sln /t:INSTALL_ALL /p:Configuration="Debug" /m
msbuild VTK.sln /t:INSTALL_ALL /p:Configuration="Release" /m
```

Here "/t" specifies project to build, /p:Configuration="<configName>" - configuration to build and "/m" - multiprocessor build (one can also specify number of processors explicitly; by default all processors are used).



