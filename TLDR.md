# TL;DR
```bash
# clone
$ git clone https://github.com/crowjdh/rtmpdump-nl.git
$ cd rtmpdump-nl

# switch LibreSSL to OpenSSL(brew-installed)
$ export LD_LIBRARY_PATH=$(brew --prefix openssl)/lib
$ export CPATH=$(brew --prefix openssl)/include
$ export PKG_CONFIG_PATH=$(brew --prefix openssl)/lib/pkgconfig

# make & install
$ make SYS=darwin
$ make SYS=darwin install
```