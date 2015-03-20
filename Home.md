Welcome to the TACMAN software wiki.

The software is organized in various components (libraries/executables) hosted in different repositories within the tacman-fp7 organization. Each repository is stand-alone and contains documentation.

# Dependencies

From an initial investigation we determined that the Consortium uses heterogeneous software frameworks. To facilitate integration activities it is preferable that software is organized in C/C++ libraries that can be easily used in different architectures (of course during development/testing/fast prototyping algorithms can be developed in other languages).

Software written in C/C++ and be compatible with gcc and Visual Studio (**TODO**: we need to specify exact versions/Linux distributions). Dependencies from other libraries/ middleware should be minimized to simplify interoperability. In any case we should keep an updated list of libraries the software depends on.

We will rely on a few tools for managing the repositories and the build system, i.e.:

* git: source management tool
* cmake: build system
* YCM: an extension for cmake written at IIT

# Getting started 

You will need at least github account. Follow this link to set up git](Setting up git).

You also need to install CMake. CMake is available for many platforms. Get binary installers for Windows from (http://www.cmake.org/) on Linux/Ubuntu you can get it from aptitude:

    sudo apt-get install cmake cmake-gui

Finally you need to install YCM (https://github.com/robotology/ycm). YCM provides a set of CMake extensions that facilitates the development of software packages like libraries. Follow instructions here:

    http://robotology.github.io/ycm/gh-pages/master/manual/ycm-installing.7.html


# Creating a new repository

From the menu in the tacman-fp7 organization, click on the green button "+ New repository", specify the name of the repository and a brief description. Use small caps and separate words with a dash \-, i.e. templage-pkg.

To clone a repository just type:

    git clone <repository-url>

i.e.

    git clone git@github.com:tacman-fp7/template-pkg.git

We will use github pages to host the repository documentation and Doxygen to write the documentation. Edit the file README.md adding a reference to the documentation, e.g.:

    http://tacman-fp7.github.io/template-pkg

The repository template-pkg contains example code and Doxygen documentation.

# Documentation

Documentation is written using Doxygen; doxygen tags should be added in the code for documenting functions and classes. Generic documentation can be written in separate files. See for example templage-pkg/doc/main.dox.

In the coding guidelines section we provide some extra tips for Doxygen.

Doxygen produces the documentation by parsing all files within a repository. After you have generated the documentation you need to upload it to the github pages so that it becomes visible. Follow these steps:

## Enable github pages for your repository

Got to settings, click on *Automatic Page Generation*, then on *Continue to Layouts*.

Now you need to generate the repository and commit it to a special git branch called gh-pages.

## Clone the repository and generate documentation

Clone the repository with the sources: 

    git clone <your-repository>

    cd <your-repository>

    mkdir doc
    cd doc

    doxygen ../doc/Doxyfile

Now you should have all the documentation in the doc directory.

Clone the repository again on a different location and switch to the gh-pages branch.

    mkdir doxygen
    cd doxygen
    git clone <your-repository>
    git checkout --orphan gh-pages
    
Clean repository/branch from all files:

    git rm -rf .

Copy the documentation files we previously generated

    cp ../<your-repository>/build/html/* ./ -r

Add, commit and push:

    git add .
    git commit -m "pushed doxygen documentation"
    git push origin gh-pages

Within some minutes or so you should see the results in:

    http://tacman-fp7.github.io/<your-repository>


Notice: the documentation needs to be re-generated and committed for changes to appear on the web.

Subsequent updated can be done as follows:

    cd <your-repository>
    doxygen ../doc/Doxyfile

    cd ../../doxygen/<your-repository>
    cp ../<your-repository>/build/html/* ./ -r
    git add .
    git commit --amend
    git push --force

Since we are not interested in keeping the history of the documentation we recommend using the options --amend and --force to reduce the size of the repository.

# Enable Automatic Tests (Continuous Integration) to your repository

You can set up your github repository so that compilation (and runtime) tests are executed automatically at every commit (or pull request).

In order to do so you have to ask one of the TACMAN administrator to enable tests for your repository. You then have to add a file called .travis.yml which contains the script that is executed by Travis.

A getting started guide is available here:

http://docs.travis-ci.com/user/getting-started/

# Coding guidelines

We define minimal set of [Coding Guidelines](coding-guidelines). This page also includes guidelines for documenting your code.

# Template repositories

Checkout the following *template* repositories. They are starting points you can use to build your own library (template-pkg) or simple executable (template-exe).

https://github.com/tacman-fp7/template-pkg

https://github.com/tacman-fp7/template-exe




