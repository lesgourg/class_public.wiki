1) I try to compile the wrapper, but I have the following error:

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
2) The `python setup.py build` works, but not the `python setup.py install --user`, is it a serious problem?

Short answer: **no**. The install part simply copies the library created to a place where python can find it from anywhere in the system. This is useful for instance to use classy from the python interpreter.

However, Monte Python imports the library directly from the `build/lib.something/` directory located in the `python` directory of CLASS. Hence, Monte Python should work even without this step succeeding.

The reason this error appears (seems to be limited to Mac) is unknown for the moment, sorry!

------------------