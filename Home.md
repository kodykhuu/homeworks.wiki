```
Author: kodykhuu
Branch: homework5
Commit: 79f3a462558c41a0f6695aeabba81432819e1c94
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Homework 4 | Strings processing library | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ✅ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ✅ |
| Homework 5 | Pixelator build | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/include/gtest/gtest.h:71,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:3:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp: In member function ‘virtual void DrawerValidationTest_InitializeWithFixedSize_Test::TestBody()’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:15:27: error: ‘struct pixelator::Size’ has no member named ‘rows’; did you mean ‘row’?
   15 |   EXPECT_EQ(drawer.size().rows, 42);
      |                           ^~~~
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/include/gtest/gtest.h:71,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:4:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp: In member function ‘virtual void ImageValidationTest_DefaultConstructorCreatesAnEmptyImage_Test::TestBody()’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:14:26: error: ‘struct pixelator::Size’ has no member named ‘cols’; did you mean ‘col’?
   14 |   EXPECT_EQ(image.size().cols, 0);
      |                          ^~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:15:26: error: ‘struct pixelator::Size’ has no member named ‘rows’; did you mean ‘row’?
   15 |   EXPECT_EQ(image.size().rows, 0);
      |                          ^~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:16:27: error: ‘struct pixelator::Size’ has no member named ‘cols’; did you mean ‘col’?
   16 |   EXPECT_EQ(drawer.size().cols, 84);
      |                           ^~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp: In member function ‘virtual void ImageValidationTest_ImageCreatedWithSizeHasCorrectSize_Test::TestBody()’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:21:33: error: no matching function for call to ‘pixelator::Image::Image(<brace-enclosed initializer list>)’
   21 |   const Image image{Size{10, 20}};
      |                                 ^
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp: In member function ‘virtual void DrawerValidationTest_SetFromImage_Test::TestBody()’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:22:25: error: no matching function for call to ‘pixelator::Image::Image(<brace-enclosed initializer list>)’
   22 |   Image image{Size{1, 2}};
      |                         ^
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:14:3: note: candidate: ‘pixelator::Image::Image(int, int)’
   14 |   Image(int rows, int cols)
      |   ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:14:3: note:   candidate expects 2 arguments, 1 provided
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:13:3: note: candidate: ‘constexpr pixelator::Image::Image()’
   13 |   Image() = default;
      |   ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:13:3: note:   candidate expects 0 arguments, 1 provided
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note: candidate: ‘pixelator::Image::Image(const pixelator::Image&)’
   11 | class Image {
      |       ^~~~~
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/drawer.hpp:5,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:14:3: note: candidate: ‘pixelator::Image::Image(int, int)’
   14 |   Image(int rows, int cols)
      |   ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note:   no known conversion for argument 1 from ‘pixelator::Size’ to ‘const pixelator::Image&’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note: candidate: ‘pixelator::Image::Image(pixelator::Image&&)’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note:   no known conversion for argument 1 from ‘pixelator::Size’ to ‘pixelator::Image&&’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:14:3: note:   candidate expects 2 arguments, 1 provided
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:13:3: note: candidate: ‘constexpr pixelator::Image::Image()’
   13 |   Image() = default;
      |   ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:13:3: note:   candidate expects 0 arguments, 1 provided
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note: candidate: ‘pixelator::Image::Image(const pixelator::Image&)’
   11 | class Image {
      |       ^~~~~
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/include/gtest/gtest.h:71,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:4:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:22:26: error: ‘struct pixelator::Size’ has no member named ‘rows’; did you mean ‘row’?
   22 |   EXPECT_EQ(image.size().rows, 10);
      |                          ^~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note:   no known conversion for argument 1 from ‘pixelator::Size’ to ‘const pixelator::Image&’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note: candidate: ‘pixelator::Image::Image(pixelator::Image&&)’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note:   no known conversion for argument 1 from ‘pixelator::Size’ to ‘pixelator::Image&&’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:23:26: error: ‘struct pixelator::Size’ has no member named ‘cols’; did you mean ‘col’?
   23 |   EXPECT_EQ(image.size().cols, 20);
      |                          ^~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp: In member function ‘virtual void ImageValidationTest_ImageCreatedWithSizeHasCorrectDefaultColor_Test::TestBody()’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:29:33: error: no matching function for call to ‘pixelator::Image::Image(<brace-enclosed initializer list>)’
   29 |   const Image image{Size{10, 20}};
      |                                 ^
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:14:3: note: candidate: ‘pixelator::Image::Image(int, int)’
   14 |   Image(int rows, int cols)
      |   ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:14:3: note:   candidate expects 2 arguments, 1 provided
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:13:3: note: candidate: ‘constexpr pixelator::Image::Image()’
   13 |   Image() = default;
      |   ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:13:3: note:   candidate expects 0 arguments, 1 provided
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note: candidate: ‘pixelator::Image::Image(const pixelator::Image&)’
   11 | class Image {
      |       ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note:   no known conversion for argument 1 from ‘pixelator::Size’ to ‘const pixelator::Image&’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note: candidate: ‘pixelator::Image::Image(pixelator::Image&&)’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note:   no known conversion for argument 1 from ‘pixelator::Size’ to ‘pixelator::Image&&’
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/include/gtest/gtest.h:71,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:4:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:35:25: error: passing ‘const pixelator::Image’ as ‘this’ argument discards qualifiers [-fpermissive]
   35 |       EXPECT_EQ(image.at(row, col), ftxui::Color{});
      |                 ~~~~~~~~^~~~~~~~~~
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:34:17: note:   in call to ‘ftxui::Color& pixelator::Image::at(int, int)’
   34 |   ftxui::Color& at(int row, int col) {
      |                 ^~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp: In member function ‘virtual void ImageTest_AtMethodSetsAndReturnsCorrectColor_Test::TestBody()’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:41:27: error: no matching function for call to ‘pixelator::Image::Image(<brace-enclosed initializer list>)’
   41 |   Image image{Size{10, 20}};
      |                           ^
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:14:3: note: candidate: ‘pixelator::Image::Image(int, int)’
   14 |   Image(int rows, int cols)
      |   ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:14:3: note:   candidate expects 2 arguments, 1 provided
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:13:3: note: candidate: ‘constexpr pixelator::Image::Image()’
   13 |   Image() = default;
      |   ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:13:3: note:   candidate expects 0 arguments, 1 provided
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note: candidate: ‘pixelator::Image::Image(const pixelator::Image&)’
   11 | class Image {
      |       ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note:   no known conversion for argument 1 from ‘pixelator::Size’ to ‘const pixelator::Image&’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note: candidate: ‘pixelator::Image::Image(pixelator::Image&&)’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note:   no known conversion for argument 1 from ‘pixelator::Size’ to ‘pixelator::Image&&’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp: In member function ‘virtual void ImageTest_CanBeConstructedByCopyingAnExistingImage_Test::TestBody()’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:47:27: error: no matching function for call to ‘pixelator::Image::Image(<brace-enclosed initializer list>)’
   47 |   Image image{Size{10, 20}};
      |                           ^
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:14:3: note: candidate: ‘pixelator::Image::Image(int, int)’
   14 |   Image(int rows, int cols)
      |   ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:14:3: note:   candidate expects 2 arguments, 1 provided
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:13:3: note: candidate: ‘constexpr pixelator::Image::Image()’
   13 |   Image() = default;
      |   ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:13:3: note:   candidate expects 0 arguments, 1 provided
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note: candidate: ‘pixelator::Image::Image(const pixelator::Image&)’
   11 | class Image {
      |       ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note:   no known conversion for argument 1 from ‘pixelator::Size’ to ‘const pixelator::Image&’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note: candidate: ‘pixelator::Image::Image(pixelator::Image&&)’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note:   no known conversion for argument 1 from ‘pixelator::Size’ to ‘pixelator::Image&&’
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/include/gtest/gtest.h:71,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:4:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:52:26: error: passing ‘const pixelator::Image’ as ‘this’ argument discards qualifiers [-fpermissive]
   52 |   EXPECT_EQ(image_copy.at(0, 0), ftxui::Color::Red);
      |             ~~~~~~~~~~~~~^~~~~~
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:34:17: note:   in call to ‘ftxui::Color& pixelator::Image::at(int, int)’
   34 |   ftxui::Color& at(int row, int col) {
      |                 ^~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp: In member function ‘virtual void ImageTest_CanBeConstructedByMovingAnExistingImage_Test::TestBody()’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:56:27: error: no matching function for call to ‘pixelator::Image::Image(<brace-enclosed initializer list>)’
   56 |   Image image{Size{10, 20}};
      |                           ^
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:14:3: note: candidate: ‘pixelator::Image::Image(int, int)’
   14 |   Image(int rows, int cols)
      |   ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:14:3: note:   candidate expects 2 arguments, 1 provided
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:13:3: note: candidate: ‘constexpr pixelator::Image::Image()’
   13 |   Image() = default;
      |   ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:13:3: note:   candidate expects 0 arguments, 1 provided
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note: candidate: ‘pixelator::Image::Image(const pixelator::Image&)’
   11 | class Image {
      |       ^~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note:   no known conversion for argument 1 from ‘pixelator::Size’ to ‘const pixelator::Image&’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note: candidate: ‘pixelator::Image::Image(pixelator::Image&&)’
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:11:7: note:   no known conversion for argument 1 from ‘pixelator::Size’ to ‘pixelator::Image&&’
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/include/gtest/gtest.h:71,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:4:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:61:26: error: passing ‘const pixelator::Image’ as ‘this’ argument discards qualifiers [-fpermissive]
   61 |   EXPECT_EQ(image_copy.at(0, 0), ftxui::Color::Red);
      |             ~~~~~~~~~~~~~^~~~~~
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:34:17: note:   in call to ‘ftxui::Color& pixelator::Image::at(int, int)’
   34 |   ftxui::Color& at(int row, int col) {
      |                 ^~
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:90: validation_tests/CMakeFiles/validation_tests.dir/image_test.cpp.o] Error 1
gmake[2]: *** Waiting for unfinished jobs....
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:76: validation_tests/CMakeFiles/validation_tests.dir/drawer_test.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1374: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake: *** [Makefile:166: all] Error 2

```

**`stdout`**
```
-- CMAKE_BUILD_TYPE: Release
-- ┌─ FTXUI options ─────────────────────
-- │ FTXUI_ENABLE_INSTALL     : ON
-- │ FTXUI_BUILD_EXAMPLES     : OFF
-- │ FTXUI_QUIET              : OFF
-- │ FTXUI_BUILD_DOCS         : OFF
-- │ FTXUI_BUILD_TESTS        : OFF
-- │ FTXUI_BUILD_TESTS_FUZZER : OFF
-- │ FTXUI_ENABLE_COVERAGE    : OFF
-- │ FTXUI_DEV_WARNINGS       : OFF
-- │ FTXUI_CLANG_TIDY         : OFF
-- └─────────────────────────────────────
-- Configuring done (0.0s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/build
[  2%] Built target gtest
[  9%] Built target screen
[ 11%] Built target gtest_main
[ 12%] Built target gmock
[ 14%] Built target stb_image_data_view
[ 16%] Built target image
[ 18%] Built target pixelate_image
[ 20%] Built target drawer
[ 59%] Built target dom
[ 61%] Built target pixelate
[ 70%] Built target tests
[ 72%] Built target gmock_main
[ 73%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/drawer_test.cpp.o
[ 97%] Built target component
[ 98%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/image_test.cpp.o

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
