Welcome to the TACMAN software wiki.

The software is organized in various components (libraries/executables) hosted in different repositories within the tacman-fp7 organization. Each repository is stand-alone and contains documentation.

# Dependencies

From an initial investigation we determined that the Consortium uses heterogeneous software frameworks. To facilitate integration activities it is preferable if software is organized in C/C++ libraries that can be easily used in different architectures. 

Software should be written in C/C++ and be compatible with gcc and Visual Studio (TODO: we need to specify exact versions/Linux distributiokns). )Dependencies from other libraries/ middleware should be minimized to simplify interoperability. In any case we should keep an updated list of libraries the software depends on.

We will rely on a few tools for managing the repositories and the build system, i.e.:

* git: source management tool
* cmake: build system
* YCM: an extension for cmake written at IIT

# Getting started 

You will need at least github account and git.

TODO: add page with instructions for getting git and setting up ssh keys.





