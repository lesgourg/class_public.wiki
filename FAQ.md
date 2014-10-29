## Class

- **On Mac OS X 10.9, 10.10, I have problems with openMP, lgomp,**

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

~~~ code
brew install gcc
~~~

- **When compiling, you get a long list of errors similar to**:

~~~ code
/var/folders/gz/z699lk_d6vxg5ml4bk72yj4h0000gp/T//ccuHPsf2.s:34300:no such
instruction: `vcomisd LC4(%rip), %xmm0'
~~~

**Solution**: this is a problem of the assembler on OSX. Try doing this:
  
  1. Modify the flags in the `Makefile` in **one** of the following two ways
     (do a `make clean; make` every time):
    a. Do not use `-march=native`  **OR**
    b. Add the additional flag `-Wa,-q` (literally with no space between `,` and `-`) after the `gcc` command.
  2. If you are using macports, try installing the package binutils.
  3. Change compiler.

## Python installation

-  **I am missing modules, scipy, numpy, matplotlib, numexpr, etc**

**On linux**: use your package manager to get those packages:

~~~ code
sudo apt-get install python-numpy python-scipy python-matplotlib ipython
ipython-notebook
~~~

This will unfortunately install a rather old version of the `ipython`
interactive interpreter. It is not such a big deal however, and you can
probably live with this.

**On Mac OS X**: there are several solutions, presented in increasing order of
difficulty.

  * Use [anaconda](https://store.continuum.io/cshop/anaconda/). Download the
    `python 2.7` version corresponding to your OS.

- **I get a missing module, but pip, the python package manager, tells me it is
  already installed**:

You can try to uninstall the `pip` module, and reinstall. For instance, if
scipy was not found, you can try (without the part in brackets at first, and if
it fails, try with the command in brackets also)

~~~ code
(sudo) pip uninstall scipy
pip install scipy (--user)
~~~

- **`pip install scipy (--user)` fails and complains about a missing Fortran
  compiler**:

The error is not so specific in fact, you have to scroll up to
see that it is a problem of missing Fortran compiler.

Assuming that you are using `brew`, which is the case where we observed this
error, you can install `gcc` with

~~~ code
brew install gcc
~~~

and try again.


## classy wrapper

-  I try to compile the wrapper, but I have the following error:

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
-  The `python setup.py build` works, but not the `python setup.py install --user`, is it a serious problem?

Short answer: **no**. The install part simply copies the library created to a place where python can find it from anywhere in the system. This is useful for instance to use classy from the python interpreter.

However, Monte Python imports the library directly from the `build/lib.something/` directory located in the `python` directory of CLASS. Hence, Monte Python should work even without this step succeeding.

The reason this error appears (seems to be limited to Mac) is unknown for the moment, sorry!

------------------
