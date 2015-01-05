Documentation
-----------

Use Doxygen to comment your code. If you do not know how to use Doxygen please check the links below. Your repository needs a txt file that configure Doxygen. Copy and paste this file from one of the template repositories:

https://github.com/tacman-fp7/template-pkg/blob/master/doc/Doxyfile

Open and edit the file to modify the project name: 

 PROJECT_NAME           = "Your repository"

In addition to the usual documentation for classes and methods we require the following:

### Main page

You need to define the main page of the documentation. There should be at least one page with the following tag:

    * \mainpage <your repository>

As a reference/template use the file main.dox in templage-pkg:

    https://github.com/tacman-fp7/template-pkg/blob/master/doc/main.dox

### Grouping

Add your executables to the tacman_modules group and libraries to the tacman_libraries group. Other groups can and will be created.

For executables, add the following lines to the main.cpp file:

        /**
         * \defgroup tacman_your_module_name your_module_name
         * \ingroup tacman_modules
        */

For libraries, add the following 

         /**
          * \defgroup tacman_your_library your_library
          * \ingroup tacman_libraries
         */

### Documentation templates

The following projects contains templates for the documentation. Keep documentation in a folder called doc inside your project.

* [TemplatePkg](https://github.com/tacman-fp7/template-pkg)
* [TemplateExe](https://github.com/tacman-fp7/template-exe)

Check carefully the files main.dox in the directory doc.

Coding Style
------------

Minimal but strong coding requirements are the following:

1. Use spaces instead of tabs to indent your code
2. Define namespaces for classes within libraries 
3. Maintain uniform styles within the same project
4. Declare ownership and license, to the project and to all files
5. Capitalization

### Use spaces instead of tabs to indent your code
This is a good practice to guarantee that the code will have the same formatting on different editors. You have to configure your editor so that it replaces tabs with spaces, clearly how to do it depends on the editor you use.

### Define namespaces for classes within libraries 

This is a good practice to avoid name clashes, but it also helps Doxygen organize the documentation.

        namespace myLibrary {
                class MyClass;
        }

        class myLibrary:MyClass{
        {
        
        };

### Maintain uniform styles within the same project

Code style may across project, but it is good practice to maintain it at least uniform within the same project. When you modify a piece of code adopt the same coding style.

### Declare ownership and license, to the project and to all files

Add a file license.txt in the root of your project that contains the full license of your code.

Within TACMAN we adopt the GNU LGPL license. Add a statement in each files to state ownership and to provide license information.

        /**
         * Copyright (C) <year> <your institution> 
         * Author <name of author>
         * email:   <your email>
         * This program is free software: you can redistribute it and/or modify
         * it under the terms of the GNU Lesser General Public License, version 3
         * as published by the Free Software Foundation.

         * This program is distributed in the hope that it will be useful, but
         * WITHOUT ANY WARRANTY; without even the implied warranty of
         * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
         * GNU Lesser General Public License for more details.

         * You should have received a copy of the GNU Lesser General Public
         * License along with this program.  If not, see
         * <http://www.gnu.org/licenses/>. 
        */

### Capitalization

We recommend the following naming conventions for C++:

1. Use CamelCase for names of classes (e.g. MyClass)
2. Normally use separate .h and .cpp files for each class, name the files like the classes (e.g. MyClass.h, MyClass.cpp)
3. Methods: use verbs and camelCase (e.g. grabImage(), setVelocity())
4. Variables: use camelCase (e.g. double pxelValue)
5. Global constants: uppercase (const int WIDTH=4)

Resources
---------

* [Doxygen](http://www.stack.nl/~dimitri/doxygen/)
* [Open Source Licenses](http://opensource.org/licenses)
