## Prerequisites
To build and run [Microsoft’s C++ REST SDK](https://github.com/microsoft/cpprestsdk) is needed to be installed in the system as a c++ library.

To view CScout's diagrams you must have the [GraphViz](http://www.graphviz.org/) dot command in your executable file path.

Front End build and deployment requires [Node Package Manager](https://www.npmjs.com/) and [NodeJS](https://nodejs.org).

Testing requires an installed version of HSQLDB. If this is already installed in your system, specify to make the absolute path of the hsqldb directory, e.g. `make HSQLDB_DIR=/usr/local/lib/hsqldb-2.3.3/hsqldb`. Otherwise, make will automatically download and unpack a local copy of HSQLDB in the current directory.

## Installation
* To build run `make`. You can also use the `-j` make option to increase the build's speed.
* To build and test, run `make test`.
* To install (typically after building and testing), run `sudo make install`.
* To see CScout in action run `make example`.