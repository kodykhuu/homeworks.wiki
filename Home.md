```
Author: kodykhuu
Branch: homework5
Commit: 27a750e6b340219a44e0c6a592bf1e544eb6ae42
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
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Run your and validation tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/build
Test project /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/build
      Start  4: Image.TestEmptyImage
      Start  2: Drawer.TestFixedDimensions
 1/18 Test  #4: Image.TestEmptyImage .............................................   Passed    0.00 sec
      Start  5: Image.TestImageZeroRows
 2/18 Test  #2: Drawer.TestFixedDimensions .......................................   Passed    0.00 sec
      Start  1: Drawer.TestEmptyDimensions
 3/18 Test  #5: Image.TestImageZeroRows ..........................................   Passed    0.00 sec
      Start  6: Image.TestImageZeroCols
 4/18 Test  #1: Drawer.TestEmptyDimensions .......................................   Passed    0.00 sec
      Start  3: Drawer.TestFullDimensions
 5/18 Test  #6: Image.TestImageZeroCols ..........................................   Passed    0.00 sec
      Start  7: Image.TestImageNonEmpty
 6/18 Test  #3: Drawer.TestFullDimensions ........................................   Passed    0.00 sec
      Start  8: DrawerValidationTest.InitializeWithFixedSize
 7/18 Test  #7: Image.TestImageNonEmpty ..........................................   Passed    0.00 sec
      Start  9: DrawerValidationTest.SetFromImage
 8/18 Test  #8: DrawerValidationTest.InitializeWithFixedSize .....................   Passed    0.00 sec
      Start 10: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage
 9/18 Test  #9: DrawerValidationTest.SetFromImage ................................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = DrawerValidationTest.SetFromImage
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from DrawerValidationTest
[ RUN      ] DrawerValidationTest.SetFromImage
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:27: Failure
Expected equality of these values:
  drawer.ToString()
    Which is: ""
  std::string{"\x1B[39m\x1B[40m \x1B[39m\x1B[49m"}
    Which is: "\x1B[39m\x1B[40m \x1B[39m\x1B[49m"

[  FAILED  ] DrawerValidationTest.SetFromImage (0 ms)
[----------] 1 test from DrawerValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] DrawerValidationTest.SetFromImage

 1 FAILED TEST

      Start 11: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize
10/18 Test #10: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage ........   Passed    0.00 sec
      Start 12: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor
11/18 Test #11: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize ...........   Passed    0.00 sec
      Start 13: ImageTest.AtMethodSetsAndReturnsCorrectColor
12/18 Test #12: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor ...   Passed    0.00 sec
      Start 14: ImageTest.CanBeConstructedByCopyingAnExistingImage
13/18 Test #13: ImageTest.AtMethodSetsAndReturnsCorrectColor .....................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = ImageTest.AtMethodSetsAndReturnsCorrectColor
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from ImageTest
[ RUN      ] ImageTest.AtMethodSetsAndReturnsCorrectColor
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:43: Failure
Expected equality of these values:
  image.at(0, 0)
    Which is: 4-byte object <00-00 00-00>
  ftxui::Color::Red
    Which is: 

[  FAILED  ] ImageTest.AtMethodSetsAndReturnsCorrectColor (0 ms)
[----------] 1 test from ImageTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] ImageTest.AtMethodSetsAndReturnsCorrectColor

 1 FAILED TEST

      Start 15: ImageTest.CanBeConstructedByMovingAnExistingImage
14/18 Test #14: ImageTest.CanBeConstructedByCopyingAnExistingImage ...............***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = ImageTest.CanBeConstructedByCopyingAnExistingImage
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from ImageTest
[ RUN      ] ImageTest.CanBeConstructedByCopyingAnExistingImage
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:49: Failure
Expected equality of these values:
  image.at(0, 0)
    Which is: 4-byte object <00-00 00-00>
  ftxui::Color::Red
    Which is: 

/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:52: Failure
Expected equality of these values:
  image_copy.at(0, 0)
    Which is: 4-byte object <00-00 00-00>
  ftxui::Color::Red
    Which is: 

[  FAILED  ] ImageTest.CanBeConstructedByCopyingAnExistingImage (0 ms)
[----------] 1 test from ImageTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] ImageTest.CanBeConstructedByCopyingAnExistingImage

 1 FAILED TEST

      Start 16: StbImageDataViewValidationTest.Initialization
15/18 Test #15: ImageTest.CanBeConstructedByMovingAnExistingImage ................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = ImageTest.CanBeConstructedByMovingAnExistingImage
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from ImageTest
[ RUN      ] ImageTest.CanBeConstructedByMovingAnExistingImage
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:58: Failure
Expected equality of these values:
  image.at(0, 0)
    Which is: 4-byte object <00-00 00-00>
  ftxui::Color::Red
    Which is: 

/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/image_test.cpp:61: Failure
Expected equality of these values:
  image_copy.at(0, 0)
    Which is: 4-byte object <00-00 00-00>
  ftxui::Color::Red
    Which is: 

[  FAILED  ] ImageTest.CanBeConstructedByMovingAnExistingImage (0 ms)
[----------] 1 test from ImageTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] ImageTest.CanBeConstructedByMovingAnExistingImage

 1 FAILED TEST

      Start 17: StbImageDataViewValidationTest.MoveConstructor
16/18 Test #16: StbImageDataViewValidationTest.Initialization ....................   Passed    0.00 sec
      Start 18: StbImageDataViewValidationTest.MoveAssignmentOperator
17/18 Test #17: StbImageDataViewValidationTest.MoveConstructor ...................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = StbImageDataViewValidationTest.MoveConstructor
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from StbImageDataViewValidationTest
[ RUN      ] StbImageDataViewValidationTest.MoveConstructor
Loaded image of size: [6, 4] with 4 channels
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/stb_image_data_view_test.cpp:36: Failure
Value of: image.empty()
  Actual: false
Expected: true

[  FAILED  ] StbImageDataViewValidationTest.MoveConstructor (0 ms)
[----------] 1 test from StbImageDataViewValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] StbImageDataViewValidationTest.MoveConstructor

 1 FAILED TEST

18/18 Test #18: StbImageDataViewValidationTest.MoveAssignmentOperator ............***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = StbImageDataViewValidationTest.MoveAssignmentOperator
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from StbImageDataViewValidationTest
[ RUN      ] StbImageDataViewValidationTest.MoveAssignmentOperator
Loaded image of size: [6, 4] with 4 channels
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/stb_image_data_view_test.cpp:55: Failure
Value of: image.empty()
  Actual: false
Expected: true

[  FAILED  ] StbImageDataViewValidationTest.MoveAssignmentOperator (0 ms)
[----------] 1 test from StbImageDataViewValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] StbImageDataViewValidationTest.MoveAssignmentOperator

 1 FAILED TEST


67% tests passed, 6 tests failed out of 18

Total Test time (real) =   0.02 sec

The following tests FAILED:
	  9 - DrawerValidationTest.SetFromImage (Failed)
	 13 - ImageTest.AtMethodSetsAndReturnsCorrectColor (Failed)
	 14 - ImageTest.CanBeConstructedByCopyingAnExistingImage (Failed)
	 15 - ImageTest.CanBeConstructedByMovingAnExistingImage (Failed)
	 17 - StbImageDataViewValidationTest.MoveConstructor (Failed)
	 18 - StbImageDataViewValidationTest.MoveAssignmentOperator (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
