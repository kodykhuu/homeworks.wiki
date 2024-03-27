```
Author: kodykhuu
Branch: homework4
Commit: 218410ce2dcfb5f691356ba32d9ee996cfe9193e
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Homework 4 | Strings processing library | Configure CMake | ✅ |
|  |  | Build code | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ❌ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Build code</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/no_strings_attached/string_split.cpp: In function ‘std::vector<std::__cxx11::basic_string<char> > no_strings_attached::Split(const string&, const string&, int)’:
/tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/no_strings_attached/string_split.cpp:31:37: warning: comparison of integer expressions of different signedness: ‘int’ and ‘std::vector<std::__cxx11::basic_string<char> >::size_type’ {aka ‘long unsigned int’} [-Wsign-compare]
   31 |         if(number_of_chunks_to_keep > splitString.size()) { return splitString; }
      |            ~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~
/usr/bin/ld: cannot find -lsplit_string: No such file or directory
collect2: error: ld returned 1 exit status
gmake[2]: *** [examples/CMakeFiles/split_strings.dir/build.make:97: examples/split_strings] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1028: examples/CMakeFiles/split_strings.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
[  4%] Building CXX object no_strings_attached/CMakeFiles/string_split.dir/string_split.cpp.o
[  9%] Building CXX object no_strings_attached/CMakeFiles/string_trim.dir/string_trim.cpp.o
[ 14%] Linking CXX static library libstring_trim.a
[ 19%] Linking CXX static library libstring_split.a
[ 19%] Built target string_split
[ 19%] Built target string_trim
[ 23%] Building CXX object external/googletest/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[ 28%] Building CXX object examples/CMakeFiles/split_strings.dir/split_strings.cpp.o
[ 33%] Linking CXX executable split_strings
[ 38%] Linking CXX static library ../../../lib/libgtest.a
[ 38%] Built target gtest

```


--------

</details>


<details><summary><b>Homework 4 | Strings processing binaries | Build code</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/no_strings_attached/string_split.cpp: In function ‘std::vector<std::__cxx11::basic_string<char> > no_strings_attached::Split(const string&, const string&, int)’:
/tmp/homework_checker/no_strings_attached_592dab5307321edc200a221db799e9f1/no_strings_attached/string_split.cpp:31:37: warning: comparison of integer expressions of different signedness: ‘int’ and ‘std::vector<std::__cxx11::basic_string<char> >::size_type’ {aka ‘long unsigned int’} [-Wsign-compare]
   31 |         if(number_of_chunks_to_keep > splitString.size()) { return splitString; }
      |            ~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~
/usr/bin/ld: cannot find -lsplit_string: No such file or directory
collect2: error: ld returned 1 exit status
gmake[2]: *** [examples/CMakeFiles/split_strings.dir/build.make:97: examples/split_strings] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1028: examples/CMakeFiles/split_strings.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
[  4%] Building CXX object no_strings_attached/CMakeFiles/string_split.dir/string_split.cpp.o
[  9%] Building CXX object no_strings_attached/CMakeFiles/string_trim.dir/string_trim.cpp.o
[ 14%] Linking CXX static library libstring_trim.a
[ 14%] Built target string_trim
[ 19%] Linking CXX static library libstring_split.a
[ 23%] Building CXX object external/googletest/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[ 23%] Built target string_split
[ 28%] Building CXX object examples/CMakeFiles/split_strings.dir/split_strings.cpp.o
[ 33%] Linking CXX executable split_strings
[ 38%] Linking CXX static library ../../../lib/libgtest.a
[ 38%] Built target gtest

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
