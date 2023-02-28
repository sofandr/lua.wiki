Собрать LUA 5.4.4 без зависимости **libgcc_s_dw2-1.dll** 

порой помогает:  
````
$ cat /etc/profile
export CC="gcc -static-libgcc -static-libstdc++"
export PKG_CONFIG_PATH=/lib/pkgconfig
````

lua-5.4.4\Makefile   
````
PLAT= mingw  
...
INSTALL_TOP= /D/bin/lua-5_4.bin
````
Собрать:
````
$ make
````

mingw32 
````
$ gcc -v
Thread model: win32
gcc version 8.1.0 (i686-win32-dwarf-rev0, Built by MinGW-W64 project)
````
Проверяем на зависимость  

````
objdump.exe -p lua54.dll | grep.exe dll                                                                                                                                                                                    lua54.dll:     file format pei-i386                                                                                                                                                                                                                                                               DLL Name: libgcc_s_dw2-1.dll                                                                                                                                                                                                                                                              DLL Name: KERNEL32.dll                                                                                                                                                                                                                                                                    DLL Name: msvcrt.dll                                   
````

компилем без зависимости от libgcc_s_dw2-1.dll

````
$ cd src
$ make "LUA_A=lua54.dll" "LUA_T=lua.exe" "AR=gcc -std=gnu99 -shared -static-libgcc -o" "RANLIB=strip --strip-unneeded"
"MYCFLAGS=-DLUA_BUILD_AS_DLL" "MYLIBS=" "MYLDFLAGS=-s" lua.exe
$ make "LUAC_T=luac.exe" luac.exe

````

Проверим зависимость: 
````
objdump.exe -p lua54.dll | grep.exe dll                                                                                                                                                                                 lua54.dll:     file format pei-i386                                                                                                                                                                                                                                                               DLL Name: KERNEL32.dll                                                                                                                                                                                                                                                                    DLL Name: msvcrt.dll                                                                                                                                                                                                                                                              Name                            0004a622 lua54.dll 

objdump.exe -p luac.exe | Dgrep.exe dll                                                                                                                                                                                          DLL Name: KERNEL32.dll                                                                                                                                                                                                                                                                    DLL Name: msvcrt.dll 
````

Зависимостей нет.


