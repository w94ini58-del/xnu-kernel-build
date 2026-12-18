# run #3  (2026-12-18T23:47:52Z)
```
brew=0
prepare=0
kernel=0
wifi=0
metal=0
```
## 机器
```
ProductName:		macOS
ProductVersion:		15.8.3
BuildVersion:		24H241
/Applications/Xcode_16.4.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS18.5.sdk
/dev/disk2s1s1   320Gi    10Gi    44Gi    20%    426k  465M    0%   /
ok bash -> /opt/homebrew/bin/bash
ok gawk -> /opt/homebrew/bin/gawk
ok gsed -> /opt/homebrew/bin/gsed
ok 7zz -> /opt/homebrew/bin/7zz
ok python3.12 -> /opt/homebrew/bin/python3.12
ok meson -> /opt/homebrew/bin/meson
ok ninja -> /opt/homebrew/bin/ninja
ok sha256sum -> /opt/homebrew/opt/coreutils/libexec/gnubin/sha256sum
```
## kernel 尾部
```
5 boards, 4 SoCs: ok
build.sh: stub /Users/runner/darwin_kernel/xnu-12377-darwin/bsd/dev/board/focaltech_fw.h (no FocalTech firmware)
build.sh: /Users/runner/darwin_kernel/xnu-12377-darwin-deps/boards: 5 boards (beryllium, enchilada, qemu-virt, redmi-note-10-je, redwood); wrote board_table.h, platforms.h, user_boards.h
build.sh: gen_headers: /Users/runner/darwin_kernel/xnu-12377-darwin-deps/boards/kconfig.h: 60 of 60 symbols on (darwin)
build.sh: downloading the macOS 26.5 SDK for its DriverKit headers
build.sh: Mach-O tools: Xcode's, from the iPhoneOS SDK
build.sh: making the SDK: links to /Users/runner/darwin_kernel/sdks/iPhoneOS16.5.sdk
build.sh: exporting the kernel's headers
build.sh: building libfirehose_kernel.a
build.sh: building libpthread_kext.a
build.sh: kernel: /Users/runner/darwin_kernel/xnu-12377-darwin/BUILD/obj/mach.development.bcm2837 (20859616 bytes), linked with apple's tools
build: the kernel: /Users/runner/darwin_kernel/xnu-12377-darwin/BUILD/obj/mach.development.bcm2837, for beryllium enchilada redwood 
```
## wifi 尾部
```
clang: warning: using sysroot for 'MacOSX' but targeting 'iPhone' [-Wincompatible-sysroot]
lx/build.sh: out/ath11k.o: 519119 bytes of code and data from 18 of the driver's files; 0 functions of the others are stubs (out/stubs.txt); asks the kernel for 51 names
5 boards, 4 SoCs: ok
build.sh: /Users/runner/darwin_kernel/xnu-12377-darwin-deps/boards: 5 boards (beryllium, enchilada, qemu-virt, redmi-note-10-je, redwood); nothing changed
build.sh: gen_headers: /Users/runner/darwin_kernel/xnu-12377-darwin-deps/boards/kconfig.h: 60 of 60 symbols on (darwin), as it was
build.sh: Mach-O tools: Xcode's, from the iPhoneOS SDK
build.sh: kernel: /Users/runner/darwin_kernel/xnu-12377-darwin/BUILD/obj/mach.development.bcm2837 (21343168 bytes), with the Wi-Fi driver, linked with apple's tools
build: the kernel: /Users/runner/darwin_kernel/xnu-12377-darwin/BUILD/obj/mach.development.bcm2837, for beryllium enchilada redwood 
```
## metal 尾部
```
  ArcturusEngine: Mach-O 64-bit bundle arm64e, 9312672 bytes
```
## prepare 尾部
```
prepare: missing: /Users/runner/darwin_kernel/kernel (hackios-xnu-kernel)
prepare: hackios-xnu-kernel at 4c336d72
prepare: missing: /Users/runner/darwin_kernel/sdks/iPhoneOS16.5.sdk
prepare: missing: ldid
prepare: ok: the tools in /Users/runner/dk/tools/bin
prepare: missing: /Users/runner/darwin_kernel/liblzfse.dylib
prepare: missing: the case-sensitive volume /Users/runner/darwin_kernel/ios27.sparsebundle
prepare: ok: /Users/runner/darwin_kernel/ios27, case-sensitive
prepare: done
```
## brew 尾部
```
  /opt/homebrew/bin/python3.12

Unversioned and major-versioned symlinks `python`, `python3`, `python-config`, `python3-config`, `pip`, `pip3`, etc. pointing to
`python3.12`, `python3.12-config`, `pip3.12` etc., respectively, are installed into
  /opt/homebrew/opt/python@3.12/libexec/bin

If you do not need a specific version of Python, and always want Homebrew's `python3` in your PATH:
  brew install python3

`idle3.12` requires tkinter, which is available separately:
  brew install python-tk@3.12

`dbm.gnu` is available separately:
  brew install python-gdbm@3.12

For more information about Homebrew and Python, see: https://docs.brew.sh/Homebrew-and-Python
[34m==>[0m [1mbison[0m
bison is keg-only, which means it was not symlinked into /opt/homebrew,
because macOS already provides this software and installing another version in
parallel can cause all kinds of trouble.

If you need to have bison first in your PATH, run:
  printf '%s\n' export\ PATH\=/opt/homebrew/opt/bison/bin:\$PATH >> /Users/runner/.bash_profile

For compilers to find bison you may need to set:
  export LDFLAGS=-L/opt/homebrew/opt/bison/lib
[34m==>[0m [1mflex[0m
flex is keg-only, which means it was not symlinked into /opt/homebrew,
because macOS already provides this software and installing another version in
parallel can cause all kinds of trouble.

If you need to have flex first in your PATH, run:
  printf '%s\n' export\ PATH\=/opt/homebrew/opt/flex/bin:\$PATH >> /Users/runner/.bash_profile

For compilers to find flex you may need to set:
  export LDFLAGS=-L/opt/homebrew/opt/flex/lib
  export CPPFLAGS=-I/opt/homebrew/opt/flex/include

For pkgconf to find flex you may need to set:
  export PKG_CONFIG_PATH=/opt/homebrew/opt/flex/lib/pkgconfig
```
## 产物
```
du: /Users/runner/darwin_kernel/ios27/.fseventsd: Permission denied
2.1G	/Users/runner/darwin_kernel
498M	/Users/runner/out
total 72
drwxr-xr-x   5 runner  staff    160 Dec 18 23:47 devices
-rwxr-xr-x   1 runner  staff  33440 Dec 18 23:47 liblzfse.dylib
drwxr-xr-x  14 runner  staff    448 Dec 18 23:47 obj
```
