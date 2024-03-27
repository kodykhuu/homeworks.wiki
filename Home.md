```
Author: kodykhuu
Branch: homework4
Commit: 4d47a7381c974a12c046b3fde8c42a748dbdfab0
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
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:76: validation_tests/CMakeFiles/validation_tests.dir/test_string_split.cpp.o] Error 1
gmake[2]: *** Waiting for unfinished jobs....
/tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/validation_tests/test_string_trim.cpp:2:10: fatal error: no_strings_attached/string_trim.h: No such file or directory
    2 | #include <no_strings_attached/string_trim.h>
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
compilation terminated.
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:90: validation_tests/CMakeFiles/validation_tests.dir/test_string_trim.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1176: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
-- CMAKE_BUILD_TYPE: Release
-- Configuring done (0.0s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/build
[ 13%] Built target tools
[ 21%] Built target gtest
[ 30%] Built target split_strings
[ 39%] Built target trim_strings
[ 47%] Built target gtest_main
[ 56%] Built target gmock
[ 60%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/test_string_split.cpp.o
[ 69%] Built target gmock_main
[ 73%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/test_string_trim.cpp.o
[ 95%] Built target tests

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

@@ -1,2 +1,3 @@

 Example program that splits strings.
-Please enter a string: Your split string: 'hello' 'world'
+Please enter a string:
+Your split string: 'hello' 'world'

```

**`stdout`**
```
Example program that splits strings.
Please enter a string: Your split string: 'hello' 'world' 

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
