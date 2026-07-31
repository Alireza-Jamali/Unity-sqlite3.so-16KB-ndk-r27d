Running these commands inside 
android-ndk-r27d\toolchains\llvm\prebuilt\windows-x86_64\bin
where I already added sqlite3.c and sqlite3.h from sqlite.org's sqlite-amalgamation-3480000.zip

aarch64-linux-android28-clang -DNDEBUG -O2 -fPIC -shared -Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384 -o libsqlite3-arm64.so sqlite3.c
armv7a-linux-androideabi28-clang -DNDEBUG -O2 -fPIC -shared -Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384 -o libsqlite3-armv7.so sqlite3.c
x86_64-linux-android28-clang -DNDEBUG -O2 -fPIC -shared -Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384 -o libsqlite3-x86_64.so sqlite3.c

made 3 sqlite3.so in corresponding folders
put them inside Assets\Plugins\Android\

verified using
%NDK%\toolchains\llvm\prebuilt\windows-x86_64\bin\llvm-readelf -l libsqlite3-arm64.so | findstr LOAD
result:
LOAD           0x000000 0x0000000000000000 0x0000000000000000 0x030310 0x030310 R   0x4000
LOAD           0x030310 0x0000000000034310 0x0000000000034310 0x0e7b30 0x0e7b30 R E 0x4000
LOAD           0x117e40 0x000000000011fe40 0x000000000011fe40 0x002158 0x0041c0 RW  0x4000
LOAD           0x119f98 0x0000000000125f98 0x0000000000125f98 0x003188 0x003738 RW  0x4000

the Align column shows 0x4000 which is 16384 bytes (16 KB).
