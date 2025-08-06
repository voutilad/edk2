# VMD uefi image

## mister gorbachev tear down this wall
So you want to build an image...

### 1. install packages
Assumes you're on `-current` as of August 2025 and that the LLVM
package is v19.

```
$ doas pkg_add \
    llvm \
    bash \
    python \
    nasm \
    make
```

### 2. initialize the pixie dust
Initialize the build environment after switching to `bash`:

```
$ cd <root of edk2 project>
$ bash
bash-5.3$ . edksetup.sh
```

### 3. make your life not suck
This step avoids having to customize the hairy build config file.

The above step 2 should create `./BaseTools/Bin/OpenBSD-amd64` (assuming
you're on an amd64 host system). It also prepends that to your `PATH`.

But now we need to fill it with symlinks:

```
bash-5.3$ for tool in \
    clang clang++ clang-cpp ld.lld lld lld-link lld-rc llvm-ar \
    llvm-lib llvm-lto llvm-lto2 llvm-rc ; \
    do \
        ln -sf "/usr/local/bin/${tool}-19" \
            "./BaseTools/Bin/OpenBSD-amd64/${tool}" ;\
    done

bash-5.3$ ln -sf "/usr/local/bin/python3" "./BaseTools/bin/OpenBSD-amd64/python"
bash-5.3$ lb -sf "/usr/local/bin/gmake" "./BaseTools/bin/OpenBSD-amd64/make"
```

### 4. build the base tools
Build base tools:

```
bash-5.3$ make -C BaseTools/
```

If things fail here, you may be missing a port or two this doc doesn't
yet account for above. Also note that this call to `make` should really
result in a call to GNU Make (`gmake`) because of the symlinks.

### 5. scare up some firmware
Easy peasy! Use the built-in `build` command/program/something that the
setup shell script creates when sourced:

```
bash-5.3$ build -p OvmfPkg/Vmd/VmdX64.dsc -t CLANGDWARF -a X64 -b DEBUG
```

If all goes well, you now have a firmware image in:

```
./Build/VmdX64/DEBUG_CLANGDWARF/FV/VMD.fd
```

Enjoy your image.


## become firmwarez haxor
The primary entry point for building an image is the `VmdX64.dsc` file.

You can tweak this file to change what modules get built in, change some
compile-time defaults, etc. Some changes are actually in `*.inf` files.

It's a confusing mess! Have fun.
