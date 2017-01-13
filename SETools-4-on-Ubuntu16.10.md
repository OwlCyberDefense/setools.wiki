This doc describes how to install setools 4 on ubuntu 16.10 with python2.7


(https://github.com/TresysTechnology/setools)

# 1、install ubuntu/python packages
````````````
$ sudo apt install gcc bison flex swig mock libbz2-dev 
$ sudo apt install libsepol1 libsepol1-dev gcc sepol-utils
$ sudo apt install libselinux1 libselinux1-dev python-selinux selinux-utils python-dev
$ sudo apt install python-enum34 python-pyqt5 python-setools python-pip python-mock python-tox
$ sudo pip install networkx 
````````````

# 2、Modify setup.py

Open setup.py,add `usr/lib/x86_64-linux-gnu` to  `base_lib_dirs`. 
````````````
 base_lib_dirs = ['.', '/usr/lib64', '/usr/lib','/usr/lib/x86_64-linux-gnu']
````````````
And add `-Wno-sign-compare` to the `extra_compile_args`
````````````
 extra_compile_args=['-Werror', '-Wextra',
                                             '-Waggregate-return',
                                             '-Wcast-align',
                                             '-Wfloat-equal',
                                             '-Wformat', '-Wformat=2',
                                             '-Winit-self', '-Winline',
                                             '-Wmissing-format-attribute',
                                             '-Wmissing-include-dirs',
                                             '-Wnested-externs',
                                             '-Wold-style-definition',
                                             '-Wpointer-arith',
                                             '-Wredundant-decls',
                                             '-Wstrict-prototypes',
                                             '-Wunknown-pragmas',
                                             '-Wwrite-strings',
                                             '-Wno-missing-field-initializers', # SWIG 3.0.2 generates partially-initialized structs
                                             '-Wno-unused-parameter', # SWIG generates functions with unused parameters
                                             '-Wno-cast-qual', # libsepol uses const-to-nonconst casts
                                             '-Wno-shadow', # SWIG generates shadow variables
                                             '-Wno-unreachable-code', # Bison generates unreachable code
                                             '-fno-exceptions',
					     '-Wno-sign-compare'],
                         swig_opts=['-Ilibqpol/include'],
                         define_macros=macros,
                         extra_objects=[static_sepol])]

````````````
# 3、build and install
````````````
# python setup.py build
# python setup.py install

````````````

#  Thanks
>  Thank  `iamantony` very much.


You can see here(https://github.com/TresysTechnology/setools/issues/162).