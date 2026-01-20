# 在vscode中使用vcpkg+cmake配置qt5项目

[源码](https://github.com/Minevitably/QtVcpkgDemo)

# 1 使用vcpkg安装qt5

安装`qt5-base`

在这里`vcpkg`​使用了`Visual Studio 2022 MSVC`编译器进行编译

```bash
vcpkg install qt5-base
```

安装耗时较长，用了将近`2h`

占用空间约`10G`

![image](assets/image-20260119231048-oof8azl.png)

# 2 配置项目

创建文件夹`QtVcpkgDemo`

在项目根目录执行

```bash
vcpkg new --application
```

声明项目用到的`qt5-base`依赖

```bash
vcpkg add port qt5-base
```

创建`CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.21)
project(QtVcpkgDemo)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt5 REQUIRED COMPONENTS Widgets)

add_executable(${PROJECT_NAME} main.cpp)

target_link_libraries(${PROJECT_NAME}
    PRIVATE Qt5::Widgets
)

```

创建源文件`main.cpp`

```cpp
#include <QApplication>
#include <QWidget>

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);

    QWidget window;
    window.setWindowTitle("Qt5 + vcpkg Test");
    window.resize(400, 300);
    window.show();

    return app.exec();
}

```

创建预设配置`CMakePresets.json`​，在这里创建了`3`个预设，第一个预设貌似会用系统默认的编译器

如果系统里之前安装了`Perl`​可能会带进来它的`strawberry`​编译器，而前面提到`vcpkg`​经典模式下安装的`qt5-base`​是使用`msvc`​编译器编译的，会出现不兼容的情况，所以如果想用这个预设应该要确保`qt5-base`是用系统默认的编译器安装的。

若使用的是`Windows`系统建议使用第二个或者第三个（最稳定）预设

![image](assets/image-20260119232201-kyg1v25.png)

```json
{
  "version": 2,
  "configurePresets": [
    {
      "name": "vcpkg",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/ninja",
      "cacheVariables": {
        "CMAKE_TOOLCHAIN_FILE": "$env{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
      }
    },
    {
      "name": "vcpkg-msvc-ninja",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/msvc",
      "cacheVariables": {
        "CMAKE_TOOLCHAIN_FILE": "$env{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake",
        "CMAKE_C_COMPILER": "cl.exe",
        "CMAKE_CXX_COMPILER": "cl.exe"
      }
    },
    {
      "name": "vcpkg-msvc-vs2022",
      "generator": "Visual Studio 17 2022",
      "binaryDir": "${sourceDir}/build/vs2022",
      "cacheVariables": {
        "CMAKE_TOOLCHAIN_FILE": "$env{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
      }
    }
  ]
}
```

创建用户级预设配置`CMakeUserPresets.json`

```json
{
  "version": 2,
  "configurePresets": [
    {
      "name": "default",
      "inherits": "vcpkg",
      "environment": {
        "VCPKG_ROOT": "C:/MIY/CppDev/vcpkg"
      }
    },
    {
      "name": "msvc-ninja",
      "inherits": "vcpkg-msvc-ninja",
      "environment": {
        "VCPKG_ROOT": "C:/MIY/CppDev/vcpkg"
      }
    },
    {
      "name": "msvc",
      "inherits": "vcpkg-msvc-vs2022",
      "environment": {
        "VCPKG_ROOT": "C:/MIY/CppDev/vcpkg"
      }
    }
  ]
}

```

# 3 运行效果

​`qt5`​项目默认会自动将`dll`复制到对应的输出目录

![image](assets/image-20260119232716-enadcse.png)

‍
