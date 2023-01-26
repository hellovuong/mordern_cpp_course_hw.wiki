```
Author: hellovuong
Branch: hw4
Commit: 44111c59a173e0f4ad07a8becce19ddc0b462d29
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
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:5:28: error: ‘Side’ has not been declared in ‘no_strings_attached’
    5 | using no_strings_attached::Side;
      |                            ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:6:28: error: ‘Trim’ has not been declared in ‘no_strings_attached’
    6 | using no_strings_attached::Trim;
      |                            ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp: In member function ‘virtual void TrimValidationTest_TrimEmpty_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:11:35: error: ‘Trim’ was not declared in this scope
   11 |   const auto trimmed_both_sides = Trim(test_string);
      |                                   ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:12:67: error: ‘Side’ has not been declared
   12 |   const auto trimmed_both_sides_explicit = Trim(test_string, ' ', Side::kBoth);
      |                                                                   ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:13:57: error: ‘Side’ has not been declared
   13 |   const auto trimmed_left_side = Trim(test_string, ' ', Side::kLeft);
      |                                                         ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:14:58: error: ‘Side’ has not been declared
   14 |   const auto trimmed_right_side = Trim(test_string, ' ', Side::kRight);
      |                                                          ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp: In member function ‘virtual void TrimValidationTest_TrimTrivial_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:23:35: error: ‘Trim’ was not declared in this scope
   23 |   const auto trimmed_both_sides = Trim(test_string);
      |                                   ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:24:67: error: ‘Side’ has not been declared
   24 |   const auto trimmed_both_sides_explicit = Trim(test_string, ' ', Side::kBoth);
      |                                                                   ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:25:57: error: ‘Side’ has not been declared
   25 |   const auto trimmed_left_side = Trim(test_string, ' ', Side::kLeft);
      |                                                         ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:26:58: error: ‘Side’ has not been declared
   26 |   const auto trimmed_right_side = Trim(test_string, ' ', Side::kRight);
      |                                                          ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp: In member function ‘virtual void TrimValidationTest_TrimCorrect_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:39:35: error: ‘Trim’ was not declared in this scope
   39 |   const auto trimmed_both_sides = Trim(test_string);
      |                                   ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:40:67: error: ‘Side’ has not been declared
   40 |   const auto trimmed_both_sides_explicit = Trim(test_string, ' ', Side::kBoth);
      |                                                                   ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:41:57: error: ‘Side’ has not been declared
   41 |   const auto trimmed_left_side = Trim(test_string, ' ', Side::kLeft);
      |                                                         ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_trim.cpp:42:58: error: ‘Side’ has not been declared
   42 |   const auto trimmed_right_side = Trim(test_string, ' ', Side::kRight);
      |                                                          ^~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_split.cpp:5:28: error: ‘Split’ has not been declared in ‘no_strings_attached’
    5 | using no_strings_attached::Split;
      |                            ^~~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_split.cpp: In member function ‘virtual void SplitValidationTest_SplitDelimeterNotFound_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_split.cpp:10:31: error: ‘Split’ was not declared in this scope
   10 |   const auto split_on_empty = Split("", " ");
      |                               ^~~~~
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_split.cpp: In member function ‘virtual void SplitValidationTest_SplitTwoWordsOnString_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_split.cpp:25:22: error: ‘Split’ was not declared in this scope; did you mean ‘split’?
   25 |   const auto split = Split(test_string, " ");
      |                      ^~~~~
      |                      split
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_split.cpp: In member function ‘virtual void SplitValidationTest_SplitMoreWords_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_split.cpp:35:22: error: ‘Split’ was not declared in this scope; did you mean ‘split’?
   35 |   const auto split = Split(test_string, "__");
      |                      ^~~~~
      |                      split
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_split.cpp: In member function ‘virtual void SplitValidationTest_RepeatedString_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/validation_tests/test_string_split.cpp:46:22: error: ‘Split’ was not declared in this scope; did you mean ‘split’?
   46 |   const auto split = Split(test_string, "_");
      |                      ^~~~~
      |                      split
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:90: validation_tests/CMakeFiles/validation_tests.dir/test_string_trim.cpp.o] Error 1
gmake[2]: *** Waiting for unfinished jobs....
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:76: validation_tests/CMakeFiles/validation_tests.dir/test_string_split.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1235: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
-- CMAKE_BUILD_TYPE: Release
-- Configuring done
-- Generating done
-- Build files have been written to: /tmp/homework_checker/no_strings_attached_495826485ff341af8c28f5114c2b8dea/build
[  8%] Built target string_split
[ 17%] Built target gtest
[ 26%] Built target string_trim
[ 34%] Built target split_strings
[ 43%] Built target gmock
[ 52%] Built target gtest_main
[ 60%] Built target trim_strings
[ 69%] Built target gmock_main
[ 78%] Built target trim_string_test
[ 86%] Built target split_string_test
[ 91%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/test_string_split.cpp.o
[ 95%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/test_string_trim.cpp.o

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
