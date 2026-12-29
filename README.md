# OBS Image Reaction Plugin
Image that reacts to sound source.

## Installing binaries
Download binaries from [official releases](https://github.com/scaledteam/obs-image-reaction/releases/).

For Windows, move "image-reaction" folder from archive into "C:\ProgramData\obs-studio\plugins\" folder. Create "plugins" folder if necessary. Don't forget to remove old plugin from Program Files or Steam folder, since now [official path is ProgramData](https://obsproject.com/kb/legacy-plugin-developer-info), which is hidden folder. 

For GNU/Linux, put "libimage-reaction" folder into "~/.config/obs-studio/plugins/" folder.

For Mac OS, follow installation instruction inside the archive.

## Building and installing for GNU/Linux:
```
git clone https://github.com/scaledteam/obs-image-reaction
cd obs-image-reaction
mkdir build
cd build
cmake ..
make
mkdir -p ~/.config/obs-studio/plugins/libimage-reaction/bin/64bit
cp libimage-reaction.so ~/.config/obs-studio/plugins/libimage-reaction/bin/64bit/
cp -r ../data  ~/.config/obs-studio/plugins/libimage-reaction/
```

## Building for Windows from GNU/Linux:
You need to download MinGW, OBS Studio source code, Wine, install OBS Studio using wine.
```
git clone https://github.com/scaledteam/obs-image-reaction
cd obs-image-reaction
mkdir build-win
cd build-win
cmake ..  -DCMAKE_SYSTEM_NAME=Windows  -DCMAKE_CXX_COMPILER=/usr/bin/x86_64-w64-mingw32-g++-win32  -DCMAKE_C_COMPILER=/usr/bin/x86_64-w64-mingw32-gcc-win32 -DLIBOBS_INCLUDE_DIR=~/git/obs-studio-27.0.1/libobs -DLIBOBS_LIB=~/.wine/drive_c/Program\ Files/obs-studio/bin/64bit/obs.dll
make
```
Now move libimage-reaction.dll into OBS Plugin directory.
