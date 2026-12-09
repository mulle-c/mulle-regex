# mulle-regex

#### 📣 Unicode regex library

A simple regular expression library fit for most purposes.

> This is a version of Henry Spencers well-known regular-expression package,
> regexp(3) adapted for unicode.

It gives C programs the ability to use egrep-style regular expressions.
It is not, alas, fully POSIX.2-compliant; that is hard.

This version is the one which is examined and explained in one chapter of
"Software Solutions in C" (Dale Schumacher, ed.; AP Professional 1994;
ISBN 0-12-632360-7), plus a couple of insignificant updates, plus one
significant bug fix (done 10 Nov 1995).

This implementation uses nondeterministic automata rather than the
deterministic ones found in some other implementations, which makes it
simpler, smaller, and faster at compiling regular expressions, but slower
at executing them.  Many users have found the speed perfectly adequate,
although replacing the insides of egrep with this code would be a mistake.

The code is in general less forgiving than the original Henry Spencers code.
For substitution you have to give the length of the destination buffer,
to protect against overflows. There are a few added convenience methods.



| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/mulle-c/mulle-regex.svg) ![standard: C11](pix/c11.svg) ![apis: ansi](pix/apis-ansi.svg) ![memory: allocator](pix/memory-allocator.svg) ![threads: threadsafe](pix/thread-threadsafe.svg) [![Build Status](https://github.com/mulle-c/mulle-regex/workflows/CI/badge.svg)](//github.com/mulle-c/mulle-regex/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for mulle-regex](https://deepwiki.com/mulle-c/mulle-regex)




## Documentation & Guides

* [API Summary](asset/dox/api/toc)




### You are here

![Overview](overview.dot.svg)





## Add

### Add mulle-regex via mulle-core

mulle-regex is a component of the
[mulle-core](//github.com/mulle-core/mulle-core) library.
In your code include its umbrella header:

``` c
#include <mulle-core/mulle-core.h>
```

Add mulle-core to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

set( MULLE__CORE_TAG "master" CACHE STRING "branch or tag to fetch mulle-core from")

FetchContent_Declare( MULLE__CORE
   GIT_REPOSITORY https://github.com/mulle-core/mulle-core.git
   GIT_TAG        "${MULLE__CORE_TAG}")
FetchContent_MakeAvailable( MULLE__CORE)

target_link_libraries( ${PROJECT_NAME} PUBLIC mulle-core)
```

Or add to your mulle-sde project with:

``` sh
mulle-sde add mulle-core/mulle-core
```




### Add mulle-regex as a cmake subproject

In your code include its header:

``` c
#include <mulle-regex/mulle-regex.h>
```

Add mulle-regex and its dependencies to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

include_directories( SYSTEM "${CMAKE_BINARY_DIR}/include")

set( MULLE__C11_TAG "master" CACHE STRING "branch or tag to fetch mulle-c11 from")

FetchContent_Declare( MULLE__C11
   GIT_REPOSITORY https://github.com/mulle-c/mulle-c11.git
   GIT_TAG        "${MULLE__C11_TAG}")
FetchContent_MakeAvailable( MULLE__C11)

set( MULLE__ALLOCATOR_TAG "master" CACHE STRING "branch or tag to fetch mulle-allocator from")

FetchContent_Declare( MULLE__ALLOCATOR
   GIT_REPOSITORY https://github.com/mulle-c/mulle-allocator.git
   GIT_TAG        "${MULLE__ALLOCATOR_TAG}")
FetchContent_MakeAvailable( MULLE__ALLOCATOR)

set( MULLE__DATA_TAG "master" CACHE STRING "branch or tag to fetch mulle-data from")

FetchContent_Declare( MULLE__DATA
   GIT_REPOSITORY https://github.com/mulle-c/mulle-data.git
   GIT_TAG        "${MULLE__DATA_TAG}")
FetchContent_MakeAvailable( MULLE__DATA)

set( MULLE__UTF_TAG "master" CACHE STRING "branch or tag to fetch mulle-utf from")

FetchContent_Declare( MULLE__UTF
   GIT_REPOSITORY https://github.com/mulle-c/mulle-utf.git
   GIT_TAG        "${MULLE__UTF_TAG}")
FetchContent_MakeAvailable( MULLE__UTF)

set( MULLE__UNICODE_TAG "master" CACHE STRING "branch or tag to fetch mulle-unicode from")

FetchContent_Declare( MULLE__UNICODE
   GIT_REPOSITORY https://github.com/mulle-c/mulle-unicode.git
   GIT_TAG        "${MULLE__UNICODE_TAG}")
FetchContent_MakeAvailable( MULLE__UNICODE)

set( MULLE__REGEX_TAG "master" CACHE STRING "branch or tag to fetch mulle-regex from")

FetchContent_Declare( MULLE__REGEX
   GIT_REPOSITORY https://github.com/mulle-c/mulle-regex.git
   GIT_TAG        "${MULLE__REGEX_TAG}")
FetchContent_MakeAvailable( MULLE__REGEX)

target_link_libraries( ${PROJECT_NAME} PUBLIC mulle-regex)
```

Or add to your mulle-sde project with:

``` sh
mulle-sde add github:mulle-c/mulle-regex
```

## Individual Install

Install all the prerequisites.

``` bash
PREFIX=/tmp/usr/local
BUILD_DIR="mulle-regex/build"

cmake -S "mulle-regex" -B "${BUILD_DIR}"    \
  -DCMAKE_BUILD_TYPE="Release"                  \
  -DCMAKE_INSTALL_PREFIX="${PREFIX}"            \
  -DCMAKE_PREFIX_PATH="${PREFIX}"               \
  -DCMAKE_C_FLAGS="-I"${PREFIX}"/include"       \
&& cmake --build "${BUILD_DIR}"  --parallel     \
&& cmake --install "${BUILD_DIR}"
```

## Acknowledgments

```
Copyright (c) 1986, 1993, 1995 by University of Toronto.
Written by Henry Spencer.  Not derived from licensed software.
Permission is granted to anyone to use this software for any
purpose on any computer system, and to redistribute it in any way,
subject to the following restrictions:

1. The author is not responsible for the consequences of use of
this software, no matter how awful, even if they arise
from defects in it.

2. The origin of this software must not be misrepresented, either
by explicit claim or by omission.

3. Altered versions must be plainly marked as such, and must not
be misrepresented (by explicit claim or omission) as being
the original software.

4. This notice must not be removed or altered.
```

The original distribution might still live at ftp://ftp.zoo.toronto.edu/pub/bookregexp.{tar|shar}.

## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  
[Henry Spencer!]() for University of Toronto  



