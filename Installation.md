### General instructions

#### Downloading

CLASS is distributed in two ways, via its homepage, http://class-code.net, and via this Github public repository. Even though the zipped archive you will find on the homepage does not match exactly what you can download here (for instance the Makefile), both are fine to download.

You can find all the releases (since the conversion to git) of CLASS on the page https://github.com/lesgourg/class_public/releases, with a choice between browsing the source code (designated with the hash code of the version), and downloading a zip or a tar.gz archive.

By clicking on the three dots `...` next to a release, you can see the commit message. Due to the internal structure of the branches used for CLASS development, you can see all commits that lead to this point.

Finally, if you want to checkout the code as a complete git repository, simply do

~~~ code
]$ git clone https://github.com/lesgourg/class_public.git class
~~~

#### Installing the main code

Whichever method you chose to download the code, the procedure does not change.

~~~ code
~]$ cd class/
class]$ make
~~~

The `make` will create both the `class` executable, the library `libclass.a`, and the Python wrapper `classy` (For more details on the installation and use of the Python wrapper, please refer to [[the detailed explanation| Python-wrapper]]). You still have to compile the C++ wrapper on your own.

Usually, the compilation returns a few lines of warning. The important thing is that it should return no errors.
You can test if the compilation of the `class` executable was successful by trying

~~~ code
class]$ ./class explanatory.ini
~~~

The code should run quickly (the execution time depends on your machine, the order of magnitude is the second) and return a bit more than 20 lines of output. The first line should start with `Running CLASS version ...` and the last line by `Writing output files in ...`. If this worked, you can test that the Python wrapper was also compiled successfully by trying

~~~ code
class]$ python
>>> import classy
>>> exit()
~~~

If Python does not complain when your type `import classy`, everything is in order.

### Compilation issues

First, you must identify where the problem occurs:

* If you cannot execute `./class explanatory.ini`, you had a problem compiling the C code, i.e. CLASS itself. Then, start reading the next paragraph **C compilation issues**. 

* If you can execute `./class explanatory.ini`, but you got an error message at the end of the compilation, and/or the above test `python; import classy` fails, then you had a problem only with the compilation of the Python wrapper `classy`. In that case: 
    * maybe you don't care, if you want to use only the C code in a terminal, and not Monte Python, nor CLASS from a Python notebook. Then, just ignore the problem, and in the future, just type `make class` instead of `make`, in order to compile only the C code. 
    * if you do care about the Python wrapper, and/or plan to use Monte Python, you must solve the wrapper compilation issue. Then you should look at the following paragraph **Python compilation issue**.

#### C compilation issue

#### Python compilation issue

### Note on installing CLASS and its Python wrapper on Maverick (WIP)

#### The clean way: install a proper C compiler and Python from package manager

With 10.9, Mac OSX now packages a default c compiler that apparently does not support OpemMP, and a Python compiled against that. If you are using Brew, fink or macports, and installed a better C compiler, you will run into problems while trying to build the classy wrapper. **Be sure that you also installed a Python from your package manager**, or you will be faced with utter non-sensical output from the command 

~~~ code
]$ python setup.py build
~~~

#### The other way

It seems you can also keep the Mac versions of the code. Here is described a way to get rid of the errors at compilation that you will certainly encounter, on [[stackoverflow | http://stackoverflow.com/questions/22313407/clang-error-unknown-argument-mno-fused-madd-python-package-installation-fa]]

##### In a nutshell:

1. Remove all the "-mno-fused-madd" in
/System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/_sysconfigdata.py
2. Remove "_sysconfigdata.pyc" and "_sysconfigdata.pyo" in
/System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/

Note that you have to use root access to make those changes.

Thanks to Eiichiro Komatsu for digging this out !