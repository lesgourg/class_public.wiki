### Note on installing CLASS and its Python wrapper on Maverick (WIP)

#### The clean way: install a proper C compiler and Python from package manager

With 10.9, Mac OSX now packages a default c compiler that apparently does not support OpemMP, and a Python compiled against that. If you are using Brew, fink or macports, and installed a better C compiler, you will run into problems while trying to build the classy wrapper. **Be sure that you also installed a Python from your package manager**, or you will be faced with utter non-sensical output from the command 

  $] python setup.py build

#### The other way (NOT FULLY TESTED, please edit)

It seems you can also keep the Mac versions of the code. However, when compiling the wrapper, it will fail. One solution seems to be to copy manually the compilation command from the output of `python setup.py build` and remove a few offending flags. One seems to be the flag

`-mno-fused-madd`

Trying to recompile without this flags seems to still generate an error, but the resulting library seems usable