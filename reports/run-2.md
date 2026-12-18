# run #2  (2026-12-18T23:38:24Z)
```
brew=0
prepare=0
kernel=0
wifi=1
metal=1
```
## 机器
```
ProductName:		macOS
ProductVersion:		15.8.3
BuildVersion:		24H241
/Applications/Xcode_16.4.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS18.5.sdk
/dev/disk2s1s1   320Gi    10Gi    44Gi    20%    426k  466M    0%   /
ok bash
ok gawk
ok gsed
ok 7zz
ok python3.12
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
usage: sha256sum [-bctwz] [files ...]
```
## metal 尾部
```

[notice] A new release of pip is available: 26.2.2 -> 26.3.1
[notice] To update, run: /Users/runner/darwin_kernel/xnu-12377-darwin-deps/build/mesa/venv/bin/python3.12 -m pip install --upgrade pip
/Users/runner/darwin_kernel/kernel/graphics/arcturus/tools/mk-mesa.sh: line 97: meson: command not found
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
## 产物
```
/Users/runner/darwin_kernel/xnu-12377-darwin-deps/host
/Users/runner/darwin_kernel/xnu-12377-darwin-deps/stage1
/Users/runner/darwin_kernel/xnu-12377-darwin-deps/sdk
/Users/runner/darwin_kernel/xnu-12377-darwin-deps/boards
/Users/runner/darwin_kernel/xnu-12377-darwin-deps/MacOSX26.5.sdk
/Users/runner/darwin_kernel/xnu-12377-darwin-deps/build
/Users/runner/darwin_kernel/kernel
/Users/runner/darwin_kernel/kernel/init
/Users/runner/darwin_kernel/kernel/crypto
/Users/runner/darwin_kernel/kernel/firmware
/Users/runner/darwin_kernel/kernel/Documentation
/Users/runner/darwin_kernel/kernel/tools
/Users/runner/darwin_kernel/kernel/drivers
/Users/runner/darwin_kernel/kernel/boot
/Users/runner/darwin_kernel/kernel/LICENSES
/Users/runner/darwin_kernel/kernel/userland
/Users/runner/darwin_kernel/kernel/security
/Users/runner/darwin_kernel/kernel/include
/Users/runner/darwin_kernel/kernel/samples
/Users/runner/darwin_kernel/kernel/components
/Users/runner/darwin_kernel/kernel/workbench
/Users/runner/darwin_kernel/kernel/arch
/Users/runner/darwin_kernel/kernel/scripts
/Users/runner/darwin_kernel/kernel/.github
/Users/runner/darwin_kernel/kernel/lib
/Users/runner/darwin_kernel/kernel/device
/Users/runner/darwin_kernel/kernel/darwin
/Users/runner/darwin_kernel/kernel/.git
/Users/runner/darwin_kernel/kernel/graphics
/Users/runner/darwin_kernel/kernel/fs
/Users/runner/darwin_kernel/kernel/kernel
/Users/runner/darwin_kernel/devices
/Users/runner/darwin_kernel/devices/beryllium
/Users/runner/darwin_kernel/devices/enchilada
/Users/runner/darwin_kernel/devices/redwood
496M	/Users/runner/out
total 72
drwxr-xr-x   5 runner  staff    160 Dec 18 23:38 devices
-rwxr-xr-x   1 runner  staff  33440 Dec 18 23:38 liblzfse.dylib
drwxr-xr-x  14 runner  staff    448 Dec 18 23:38 obj
```
