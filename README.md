## Building `libsqlite3.so` with 16 KB Page Size Support

To make SQLite compatible with Android's 16 KB memory page size requirement, I rebuilt `libsqlite3.so` using Android NDK r27d.

### 1. Prepare the source

Download the SQLite amalgamation package from sqlite.org (e.g. `sqlite-amalgamation-3480000.zip`) and copy the following files into:

```text
android-ndk-r27d/
└── toolchains/
    └── llvm/
        └── prebuilt/
            └── windows-x86_64/
                └── bin/
                    ├── sqlite3.c
                    └── sqlite3.h
```

### 2. Build the libraries

Run the following commands from the `bin` directory:

```bash
aarch64-linux-android28-clang -DNDEBUG -O2 -fPIC -shared -Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384 -o libsqlite3.so sqlite3.c

armv7a-linux-androideabi28-clang -DNDEBUG -O2 -fPIC -shared -Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384 -o libsqlite3.so sqlite3.c

x86_64-linux-android28-clang -DNDEBUG -O2 -fPIC -shared -Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384 -o libsqlite3.so sqlite3.c
```

This produces three shared libraries:

- `libsqlite3.so`
- `libsqlite3.so`
- `libsqlite3.so`

Naming is important, name is expected to be "libsqlite3.so", Place the generated libraries into:

```text
Assets/Plugins/Android/
```

### 3. Verify the page alignment

Use `llvm-readelf` to verify that the library was built with a 16 KB page size:

```bash
%NDK%\toolchains\llvm\prebuilt\windows-x86_64\bin\llvm-readelf -l libsqlite3-arm64.so | findstr LOAD
```

Expected output:

```text
LOAD           0x000000 0x0000000000000000 0x0000000000000000 0x030310 0x030310 R   0x4000
LOAD           0x030310 0x0000000000034310 0x0000000000034310 0x0e7b30 0x0e7b30 R E 0x4000
LOAD           0x117e40 0x000000000011fe40 0x000000000011fe40 0x002158 0x0041c0 RW  0x4000
LOAD           0x119f98 0x0000000000125f98 0x0000000000125f98 0x003188 0x003738 RW  0x4000
```

If the **Align** column shows `0x4000`, the library is aligned to **16 KB (16384 bytes)** and is compatible with Android devices that require 16 KB memory pages.
The Attached Release to this repository is verified the same way and ready to use.
