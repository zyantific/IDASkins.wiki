These are the steps I took to successfully build IDASkins for IDA 7.0 on my MacOS 10.13 (High Sierra).

    $ git clone https://github.com/zyantific/IDASkins.git
    $ cd IDASkins
    $ git clone https://github.com/zyantific/ida-cmake.git

to build run:

    $ ida-cmake/build.py -i 'path_to_ida_sdk' -t 7.0 --idaq-path '/Applications/IDA Pro 7.0/ida64.app/Contents/MacOS/'

if you get an error stating 
> Could not find a package configuration file provided by "Qt5Widgets” etc...

Fix it by installing qt using brew:

    $ brew install qt5

Locate where it is installed (for me it was **/usr/local/Cellar/qt/5.9.3**) using:

    $ brew info qt5

Copy the path then modify: 
> ./ida-cmake/build.py

by finding the line (#163) where it says: **if args.idaq_path:**
and append this line at (#166):

> cmake_cmd.append('-DCMAKE_PREFIX_PATH=/usr/local/Cellar/qt/5.9.3')

After that try building again:

    $ ida-cmake/build.py -i 'path_to_ida_sdk' -t 7.0 --idaq-path '/Applications/IDA Pro 7.0/ida64.app/Contents/MacOS/'

If you need help building IDA7.0 SDK, I'll be happy to share my steps.

I hope this helps someone out there.
