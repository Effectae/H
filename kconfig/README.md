# My Kernel Config on gentoo-sources

## Overview

Its based config is tinyconfig.

## Apply

```bash
$ make tinyconfig
$ $KERNEL/scripts/kconfig/merge_config.sh $KCONFIG/config.d/*.config
```

## Build

```bash
$ make O=<you_out> LLVM=<LLVM-VERSION or 1> -j$(nproc)
```
