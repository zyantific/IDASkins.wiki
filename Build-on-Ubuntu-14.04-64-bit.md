IDA Pro binaries are always distributed as 32-bit (even IDA 64, which opens 64-bit binaries), so a 64-bit version of libqt must be used. CMake uses the `qmake` program to determine which QT library should be linked in. We need to make sure that CMake uses the 32-bit version of `qmake` using the `CMAKE_PREFIX_PATH` option.

## Steps

1. Install 32-bit libqt. On Ubuntu 14.04, you can run:
    ~~~
    sudo apt-get install libqt4-dev:i386
    ~~~

2. Build the plugin, passing in correct `qmake` binary. You can use the Python build script:
    ~~~
    python ./build_binary_dist.py -t 6.7 \
        /path/to/ida/sdks \
        unix \
        -DCMAKE_PREFIX_PATH=/usr/lib/i386-linux-gnu/qt4/bin/qmake
    ~~~