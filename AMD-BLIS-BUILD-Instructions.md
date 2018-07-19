Here are the build instructions for AMD BLIS 

Single-thread BLIS : This version is not thread-safe when used with multi-threaded application

1. $ ./configure --enable-shared --enable-cblas --prefix=<path to install>  zen 

2. $ make

3. $ make install

Multi-thread version : This version is thread-safe and can be used with multi-threaded application

1. $ ./configure --enable-shared --enable-cblas --enable-threading=[Mode] --prefix=<path to install>  zen 

[Mode] values can be openmp,pthread,no. "no" will disable multi-threading.

2. $ make

3. $ make install