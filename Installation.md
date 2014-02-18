### Note on installing CLASS and its Python wrapper on Maverick (WIP)

With 10.9, Mac OSX now packages a default c compiler that apparently does not support OpemMP, and a Python compiled against that. If you are using Brew, fink or macports, and installed a better C compiler, you will run into problems while trying to build the classy wrapper. **Be sure that you also installed a Python from your package manager**, or you will be faced with utter non-sensical output from the command 

  $] python setup.py build
