```
Author: hellovuong
Branch: hw4
Commit: c4cd220e3d6c49e9ce07058bc75d2e8cdd83c6c7
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ✅ |
|  |  | Guess after some searching | ✅ |
| Homework 4 | Strings processing library | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ✅ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_split.cpp:2:10: fatal error: no_strings_attached/string_split.h: No such file or directory
    2 | #include <no_strings_attached/string_split.h>
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
compilation terminated.
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:76: validation_tests/CMakeFiles/validation_tests.dir/test_string_split.cpp.o] Error 1
gmake[2]: *** Waiting for unfinished jobs....
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:2:10: fatal error: no_strings_attached/string_trim.h: No such file or directory
    2 | #include <no_strings_attached/string_trim.h>
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
compilation terminated.
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:90: validation_tests/CMakeFiles/validation_tests.dir/test_string_trim.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1205: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
-- CMAKE_BUILD_TYPE: Release
-- Configuring done
-- Generating done
-- Build files have been written to: /tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/build
[ 13%] Built target tools
[ 22%] Built target gtest
[ 31%] Built target trim_strings
[ 40%] Built target split_strings
[ 50%] Built target gmock
[ 59%] Built target gtest_main
[ 68%] Built target gmock_main
[ 77%] Built target trim_string_test
[ 81%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/test_string_split.cpp.o
[ 90%] Built target split_string_test
[ 95%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/test_string_trim.cpp.o

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
