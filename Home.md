```
Author: kodykhuu
Branch: homework5
Commit: d467a336cebf65fe8860c7b29f9ce677e1224f18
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
| Homework 5 | Pixelator build | Configure CMake | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Configure CMake</b></summary>


**`Status code`** 1

**`stderr`**
```css
CMake Error at pixelator/CMakeLists.txt:4 (target_link_libraries):
  Cannot specify link libraries for target "tests" which is not built by this
  project.



```

**`stdout`**
```
-- The C compiler identification is GNU 11.4.0
-- The CXX compiler identification is GNU 11.4.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- CMAKE_BUILD_TYPE: Release
-- Configuring incomplete, errors occurred!

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
