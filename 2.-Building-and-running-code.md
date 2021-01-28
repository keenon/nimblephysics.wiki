We use CMake as our build system, and Python setuptools to bundle our Python wheels that get uploaded to PyPI.

## Building and Running C++ Tests:

In everyday use, you may often find yourself only interacting with the C++ code. When that happens, your points of entry for running C++ code are the tests. If you've followed the instructions in [setting up your environment](https://github.com/keenon/diffdart/wiki/Setting-up-your-dev-environment) you now have a VSCode instance set up and ready to build the code. The VSCode instance also comes bundled with a number of helpful plugins. One of those plugins is for interacting with CMake. That's the easiest way to run (and debug) tests.

Here's the [official tutorial on the CMake plugin](https://code.visualstudio.com/docs/cpp/cmake-linux). It's definitely recommended reading.

If you don't have time to read docs, here are some simple instructions to get up and running:
1. On the left tool bar, you'll find at the bottom of the list of tools one with the CMake logo (when you mouse over it it says "CMake"). Click on that.
2. At the top of the window that pops up, directly to the right of "CMAKE: PROJECT OUTLINE" is an icon of a document with an arrow sticking out of it. It says "Configure all projects" when you mouse over it. Click on that. If you get an error about CMakeCache being out of date, open up a terminal (at the bottom of your window) and `rm -rf build/` to clear your build cache. Then try again.
3. Once you've configured your project, there's a number of folders that appear under a heading "dart":
- `dart`
- `python`
- `unittests`
- `examples`
- `tutorials`
- `uninstall`

Click on `unittests` to open it up. In here you should see a bunch of new folders:
- `benchmarks`
- `comprehensive`
- `regression`
- `unit`
- `gtest`
- `gtest_main`

Most useful tests live either in `comprensive` or `unit`. If you open those up, you'll see a long list of tests. You can right click on any of these tests and select "Run" or "Debug" from the list of options that appear.

For example, try right clicking on `unittests/comprensive/test_CollideGradient` and selecting "Debug". That should compile the code (which can take a while) and then run the `test_CollideGradient.cpp` code in the VSCode debugger (which is just a nice GUI on top of `gdb`).

## Building and running Python wheels:

There are two ways to do this.

From the CMake plugin in VSCode, you can navigate to `python/_diffdart/_diffdart` and right click and "Build". This will build ONLY the `_diffdart.so` binary, and will not package it up with Python. This is a good option if you're just trying to check if your code will compile.

You can also run `$PYTHON setup.py sdist bdist_wheel` from a VSCode terminal. This will build an entire Python wheel, similar to the ones we ship to PyPI. If you then run `${PYTHON} -m auditwheel repair NAME_OF_YOUR_WHEEL_HERE`, this will bundle any dynamically linked libraries into the `_diffdart.so` library that's in your wheel (to make it portable), and then your new wheel will be exactly the same as the ones our CI system generates for PyPI. You can move this wheel around, install it, send it to friends, etc.