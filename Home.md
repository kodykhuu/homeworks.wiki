```
Author: kodykhuu
Branch: homework4
Commit: ad9758e05f670d988f51501150b00255f8136f68
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Homework 4 | Strings processing library | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ❌ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/validation_tests/test_string_split.cpp:2:10: fatal error: no_strings_attached/string_split.h: No such file or directory
    2 | #include <no_strings_attached/string_split.h>
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
compilation terminated.
/tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/validation_tests/test_string_trim.cpp:2:10: fatal error: no_strings_attached/string_trim.h: No such file or directory
    2 | #include <no_strings_attached/string_trim.h>
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:76: validation_tests/CMakeFiles/validation_tests.dir/test_string_split.cpp.o] Error 1
compilation terminated.
gmake[2]: *** Waiting for unfinished jobs....
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:90: validation_tests/CMakeFiles/validation_tests.dir/test_string_trim.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1148: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
-- CMAKE_BUILD_TYPE: Release
-- Configuring done (0.0s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/build
[ 14%] Built target tools
[ 23%] Built target gtest
[ 33%] Built target split_strings
[ 42%] Built target gtest_main
[ 52%] Built target gmock
[ 57%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/test_string_split.cpp.o
[ 61%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/test_string_trim.cpp.o
[ 71%] Built target gmock_main

```


--------

</details>


<details><summary><b>Homework 4 | Strings processing binaries | Split string</b></summary>


**`Status code`** 13

**`Input`**
```
echo "hello world" | ./build/examples/split_strings
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1 +1,3 @@

-
+Example program that splits strings.
+Please enter a string:
+Your split string: 'hello' 'world'

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
