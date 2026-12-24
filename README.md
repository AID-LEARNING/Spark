# FalconSpark

The [spark](https://github.com/EndstoneMC/spark) profiler for [Falcon](https://github.com/Falcon-MC/Falcon): flame
graphs, tick monitor and health reports, through `/spark`.

It is an internal plugin: it uses the server's own classes, so it only loads in the exact server build it was compiled
against.

## Requirements

- Linux
- A Falcon with [#1018](https://github.com/Falcon-MC/Falcon/pull/1018): the plugin reads the last tick time and the
  block actor count added there. No release has them yet, 1.0.8 included.
- CMake 3.29, Ninja, `make`, the compiler the server was built with, zlib, OpenSSL and libcurl with their headers

## Build

Download `FalconSDK-linux.tar.gz` of your server's release and extract it, then:

```sh
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DFALCON_SDK_DIR=/path/to/FalconSDK
cmake --build build
```

With a server you built yourself, pass `-DFALCON_BUILD_DIR=/path/to/Falcon/build` instead.

## Install

Put `libFalconSpark.so` and `plugin.json` in `plugins/FalconSpark/` and restart the server. `/spark` is for operators who
manage the server.

## Credits and license

Written by SenseiTarzan. spark is made by EndstoneMC and its contributors, after the original by lucko.

The plugin links spark, which is under the GPL-3.0, so it is distributed under the [GPL-3.0](LICENSE) too. Falcon itself
stays under the LGPL-3.0.
