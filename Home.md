# Add support for LLVM 12

## Simple Backend
```
➜  symcc git:(master) ✗ take build
➜  build git:(master) ✗ cmake -G Ninja -DQSYM_BACKEND=OFF -DZ3_TRUST_SYSTEM_VERSION=ON  ../
-- The C compiler identification is GNU 9.3.0
-- The CXX compiler identification is GNU 9.3.0
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Found ZLIB: /usr/lib/x86_64-linux-gnu/libz.so (found version "1.2.11") 
-- Found LLVM 12.0.0
-- Using LLVMConfig.cmake from /usr/lib/llvm-12/cmake
CMake Warning at CMakeLists.txt:81 (message):
  The software has been developed for LLVM 8 through 11; it is unlikely to
  work with other versions!


-- Configuring done
-- Generating done
-- Build files have been written to: /home/alberto/symcc-redo/symcc/build
➜  build git:(master) ✗ ninja check
[5/14] Performing configure step for 'SymRuntime'
-- The C compiler identification is GNU 9.3.0
-- The CXX compiler identification is GNU 9.3.0
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Could NOT find Z3 (missing: Z3_DIR)
-- Configuring done
-- Generating done
CMake Warning:
  Manually-specified variables were not used by the project:

    LLVM_DIR


-- Build files have been written to: /home/alberto/symcc-redo/symcc/build/SymRuntime-prefix/src/SymRuntime-build
[7/14] Performing build step for 'SymRuntime'
[1/7] Building CXX object simple_backend/CMakeFiles/SymRuntime.dir/__/Config.cpp.o
[2/7] Building CXX object simple_backend/CMakeFiles/SymRuntime.dir/__/Shadow.cpp.o
[3/7] Building CXX object simple_backend/CMakeFiles/SymRuntime.dir/__/GarbageCollection.cpp.o
[4/7] Building CXX object simple_backend/CMakeFiles/SymRuntime.dir/__/RuntimeCommon.cpp.o
[5/7] Building CXX object simple_backend/CMakeFiles/SymRuntime.dir/__/LibcWrappers.cpp.o
[6/7] Building CXX object simple_backend/CMakeFiles/SymRuntime.dir/Runtime.cpp.o
[7/7] Linking CXX shared library libSymRuntime.so
[13/14] Testing the system...
-- Testing: 16 tests, 4 workers --
PASS: compiler :: arrays.c (1 of 16)
PASS: compiler :: bswap.c (2 of 16)
PASS: compiler :: file_input.c (3 of 16)
PASS: compiler :: if.c (4 of 16)
PASS: compiler :: integers.c (5 of 16)
PASS: compiler :: globals.c (6 of 16)
PASS: compiler :: large_alloc.c (7 of 16)
PASS: compiler :: memcpy.c (8 of 16)
PASS: compiler :: loop.c (9 of 16)
PASS: compiler :: pointers.c (10 of 16)
PASS: compiler :: read.c (11 of 16)
PASS: compiler :: strings.c (12 of 16)
PASS: compiler :: structs.c (13 of 16)
PASS: compiler :: regression/cxa_vector.ll (14 of 16)
PASS: compiler :: switch.c (15 of 16)
PASS: compiler :: floats.c (16 of 16)

Testing Time: 2.42s
  Passed: 16
➜  build git:(master) ✗
```

All worked ok just out of the box

## QSYM

```
➜  build git:(master) ✗ ninja check
[1/4] Performing build step for 'SymRuntime'
ninja: no work to do.
[3/4] Testing the system...
-- Testing: 16 tests, 4 workers --
PASS: compiler :: floats.c (1 of 16)
PASS: compiler :: file_input.c (2 of 16)
PASS: compiler :: arrays.c (3 of 16)
PASS: compiler :: bswap.c (4 of 16)
PASS: compiler :: integers.c (5 of 16)
PASS: compiler :: large_alloc.c (6 of 16)
PASS: compiler :: if.c (7 of 16)
PASS: compiler :: globals.c (8 of 16)
PASS: compiler :: memcpy.c (9 of 16)
PASS: compiler :: read.c (10 of 16)
PASS: compiler :: loop.c (11 of 16)
PASS: compiler :: pointers.c (12 of 16)
PASS: compiler :: strings.c (13 of 16)
PASS: compiler :: switch.c (14 of 16)
PASS: compiler :: structs.c (15 of 16)
PASS: compiler :: regression/cxa_vector.ll (16 of 16)

Testing Time: 1.58s
  Passed: 16
➜  build git:(master) ✗ 
```

All worked ok just out of the box

# Add support for LLVM 13

ATM it fails...

```
➜  build git:(master) ✗ cmake -G Ninja -DQSYM_BACKEND=OFF -DZ3_TRUST_SYSTEM_VERSION=ON  ../
-- Found LibXml2: /usr/lib/x86_64-linux-gnu/libxml2.so (found version "2.9.10") 
-- Found LLVM 13.0.1
-- Using LLVMConfig.cmake from /usr/lib/llvm-13/cmake
CMake Warning at CMakeLists.txt:81 (message):
  The software has been developed for LLVM 8 through 11; it is unlikely to
  work with other versions!


-- Configuring done
-- Generating done
-- Build files have been written to: /home/alberto/symcc/build
➜  build git:(master) ✗ ninja
[1/9] Performing configure step for 'SymRuntime'
-- Could NOT find Z3 (missing: Z3_DIR)
-- Configuring done
-- Generating done
CMake Warning:
  Manually-specified variables were not used by the project:

    LLVM_DIR


-- Build files have been written to: /home/alberto/symcc/build/SymRuntime-prefix/src/SymRuntime-build
[2/9] Performing build step for 'SymRuntime'
ninja: no work to do.
[6/9] Building CXX object CMakeFiles/Symbolize.dir/compiler/Main.cpp.o
FAILED: CMakeFiles/Symbolize.dir/compiler/Main.cpp.o 
/usr/bin/c++  -DSymbolize_EXPORTS -isystem /usr/lib/llvm-13/include -std=c++17 -Wredundant-decls -Wcast-align -Wmissing-include-dirs -Wswitch-default -Wextra -Wall -Winvalid-pch -Wredundant-decls -Wformat=2 -Wmissing-format-attribute -Wformat-nonliteral -Werror -fPIC   -D_GNU_SOURCE -D__STDC_CONSTANT_MACROS -D__STDC_FORMAT_MACROS -D__STDC_LIMIT_MACROS -MD -MT CMakeFiles/Symbolize.dir/compiler/Main.cpp.o -MF CMakeFiles/Symbolize.dir/compiler/Main.cpp.o.d -o CMakeFiles/Symbolize.dir/compiler/Main.cpp.o -c ../compiler/Main.cpp
../compiler/Main.cpp: In function ‘void addSymbolizePass(const llvm::PassManagerBuilder&, llvm::legacy::PassManagerBase&)’:
../compiler/Main.cpp:27:10: error: cannot convert ‘SymbolizePass*’ to ‘llvm::Pass*’
   27 |   PM.add(new SymbolizePass());
      |          ^~~~~~~~~~~~~~~~~~~
      |          |
      |          SymbolizePass*
In file included from ../compiler/Main.cpp:15:
/usr/include/llvm-13/llvm/IR/LegacyPassManager.h:48:26: note:   initializing argument 1 of ‘virtual void llvm::legacy::PassManagerBase::add(llvm::Pass*)’
   48 |   virtual void add(Pass *P) = 0;
      |                    ~~~~~~^
In file included from /usr/include/llvm-13/llvm/Pass.h:338,
                 from /usr/include/llvm-13/llvm/IR/LegacyPassManager.h:19,
                 from ../compiler/Main.cpp:15:
/usr/include/llvm-13/llvm/PassSupport.h: In instantiation of ‘llvm::RegisterPass<passName>::RegisterPass(llvm::StringRef, llvm::StringRef, bool, bool) [with passName = SymbolizePass]’:
../compiler/Main.cpp:31:77:   required from here
/usr/include/llvm-13/llvm/PassSupport.h:98:33: error: ‘ID’ is not a member of ‘SymbolizePass’
   98 |       : PassInfo(Name, PassArg, &passName::ID,
      |                                 ^~~~~~~~~~~~~
[8/9] Building CXX object CMakeFiles/Symbolize.dir/compiler/Pass.cpp.o
ninja: build stopped: subcommand failed.
➜  build git:(master) ✗
```