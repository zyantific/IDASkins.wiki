On macOS, Qt needs to be built from source, configured like so:

```
./configure -release -qtnamespace QT -qpa cocoa -platform macx-clang-32 -sdk macosx10.11 -shared -opensource -nomake examples -nomake tests -skip qtwebengine -confirm-license
```
IDA 6.9 and 6.95 use Qt 5.6.0 with a few custom configure switches. 

Afterwards, the plugin can be compiled using:
```
export PATH=/Volumes/Storage/Qt/Mac/qt-5.6.1/qtbase/bin:$PATH
./build_binary_dist.py --ida-sdks-path /Volumes/Untitled/Users/athre0z/Desktop/RE/ida-sdks --platform unix --target-version 6.9 --idaq-path /Applications/IDA\ Pro\ Demo.app/Contents/MacOS
```