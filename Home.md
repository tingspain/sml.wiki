## Install On Windows:

1. Install cygwin from --> https://www.cygwin.com/
2. Once cygwin has been installed, then lets install apt-cyg by the following commands within cygwin:

```
$ lynx -source https://github.com/tingspain/sml/blob/master/apt-cyg > apt-cyg
$ install apt-cyg /bin
```

2. Once apt-get has been installed, then lets install wget, which is the default app used by apt-cyg instead of lynx:

```
$ apt-cyg install wget
```

3.Now that we can install easy any package from within cygwin, lets install the required dependencies for SML.
* Git
```
$ apt-cyg install git
```

* make 
```
$ apt-cyg install make`
```

* gcc-core and gcc-cpp   
```
$ apt-cyg install gcc-core
$ apt-cyg install gcc-g++
```

* boost
```
$ apt-cyg install libboost-devel
```

##Optional Dependencies:
* Doxygen
```
$ apt-cyg install doxygen
```