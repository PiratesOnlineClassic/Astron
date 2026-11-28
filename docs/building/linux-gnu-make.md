Building with GNU _Make_ on Linux
-----------------------------------

### Dependencies ###
You will need to, of-course, clone the repository.
After you have the repository you will need to download and build Astron's
dependencies.  See the [building readme](build-readme.md) for instructions.


### Compiling ###
After setting up your environment you can compile with any of the following:

**For release:**

    cmake -DCMAKE_BUILD_TYPE=Release . && make

**For development (with Trace and Debug messages):**

	cmake -DCMAKE_BUILD_TYPE=Debug . && make

**For development (without Trace and Debug messages):**

	cmake . && make

### Modern GCC ###
Warnings remain errors for handwritten code. The generated Bison parser keeps
`free-nonheap-object` warnings visible without treating them as errors, when GCC
supports that flag. No global warning suppression is needed.

To rebuild an existing out-of-source build after pulling these fixes, remove any
previous global warning workaround and use a small worker count on memory-limited
servers:

```
cd build
cmake .. -DCMAKE_CXX_FLAGS=""
cmake --build . --parallel 2
```

If you have other custom `CMAKE_CXX_FLAGS`, preserve them and remove only the
temporary `-Wno-error=free-nonheap-object` flag.


### Handling Build Artifacts ###
When contributing to the Astron repository or a branch you should not add build
artifacts to your commit.  Because build artifacts vary wildly between all the
operating systems and compilers that Astron will compile with, they are not
included in the `.gitignore` file.

Instead, edit the `.git/info/exclude` file for your local clone.

The following should be added for GNU Make on Linux:  
```
## Compilation Artifacts ##
astrond
*.[oa]
CMakeCache.txt
CMakeFiles/
cmake_install.cmake
Makefile
```
