```
Author: kodykhuu
Branch: homework5
Commit: 113711ef2990c5467510a2eb23a81e4078b547b3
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
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:4:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp: In member function ‘virtual void ImageValidationTest_ImageCreatedWithSizeHasCorrectDefaultColor_Test::TestBody()’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:35:25: error: passing ‘const pixelator::Image’ as ‘this’ argument discards qualifiers [-fpermissive]
   35 |       EXPECT_EQ(image.at(row, col), ftxui::Color{});
      |                 ~~~~~~~~^~~~~~~~~~
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:38:17: note:   in call to ‘ftxui::Color& pixelator::Image::at(int, int)’
   38 |   ftxui::Color& at(int row, int col) {
      |                 ^~
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/include/gtest/gtest.h:71,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:4:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp: In member function ‘virtual void ImageTest_CanBeConstructedByCopyingAnExistingImage_Test::TestBody()’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:52:26: error: passing ‘const pixelator::Image’ as ‘this’ argument discards qualifiers [-fpermissive]
   52 |   EXPECT_EQ(image_copy.at(0, 0), ftxui::Color::Red);
      |             ~~~~~~~~~~~~~^~~~~~
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:38:17: note:   in call to ‘ftxui::Color& pixelator::Image::at(int, int)’
   38 |   ftxui::Color& at(int row, int col) {
      |                 ^~
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/include/gtest/gtest.h:71,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:4:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp: In member function ‘virtual void ImageTest_CanBeConstructedByMovingAnExistingImage_Test::TestBody()’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:61:26: error: passing ‘const pixelator::Image’ as ‘this’ argument discards qualifiers [-fpermissive]
   61 |   EXPECT_EQ(image_copy.at(0, 0), ftxui::Color::Red);
      |             ~~~~~~~~~~~~~^~~~~~
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/image.hpp:38:17: note:   in call to ‘ftxui::Color& pixelator::Image::at(int, int)’
   38 |   ftxui::Color& at(int row, int col) {
      |                 ^~
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:90: validation_tests/CMakeFiles/validation_tests.dir/image_test.cpp.o] Error 1
gmake[2]: *** Waiting for unfinished jobs....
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
