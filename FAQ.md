## Class

1. **On Mac OS X 10.9, 10.10, I have problems with openMP, lgomp,**

Namely, all the `.c` files compile, but at the linking stage, to create the
`class` executable file, there is the following error:

~~~ code
ld: library not found for -lgomp

clang: error: linker command failed with exit code 1 (use -v to see
invocation)
~~~

The problem is that you are using `clang`, the default `C` Compiler on modern
Mac OS X distributions. This compiler unfortunately does not support `OpenMP`,
and deals with parallelization differently.

**Simple solution**: in the `Makefile`, please modify the following line:

~~~ code
# your openmp flag (comment for compiling without openmp)
OMPFLAG   = -fopenmp
#OMPFLAG   = -mp -mp=nonuma -mp=allcores -g
#OMPFLAG   = -openmp
~~~

by

~~~ code
# your openmp flag (comment for compiling without openmp)
#OMPFLAG   = -fopenmp
#OMPFLAG   = -mp -mp=nonuma -mp=allcores -g
#OMPFLAG   = -openmp
~~~

This way, no `OMPFLAG` will be set, and no problem will appear (but `class`
will be slow). After this, please enter in your terminal:

~~~ code
make clean; make -j
~~~

**Recommended solution**: ideally, you should install a more modern `C`
compiler, such as `gcc-4.8` or `gcc-4.9`. You can do this by using
[brew](http://brew.sh/), and doing

**THOMAS**

--------------------


## classy wrapper

2. I try to compile the wrapper, but I have the following error:

~~~ code
cannot find -lclass
collect2: ld returned 1 exit status
error: command 'gcc' failed with exit status 1
~~~

It means the file `libclass.a` was not found by the wrapper. The possible solution to that problem is that you forgot to build this file when installing `CLASS`. Go back one directory, and then compile `CLASS` with the option (`all`), meaning with no options at all:

~~~ code
cd ../
make
~~~

This should properly build the library. Then go back to the `python` subfolder and retry the installation:

~~~ code
cd python/
python setup.py install --user
~~~
------------
3. The `python setup.py build` works, but not the `python setup.py install --user`, is it a serious problem?

Short answer: **no**. The install part simply copies the library created to a place where python can find it from anywhere in the system. This is useful for instance to use classy from the python interpreter.

However, Monte Python imports the library directly from the `build/lib.something/` directory located in the `python` directory of CLASS. Hence, Monte Python should work even without this step succeeding.

The reason this error appears (seems to be limited to Mac) is unknown for the moment, sorry!

------------------
