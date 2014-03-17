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
2) ?