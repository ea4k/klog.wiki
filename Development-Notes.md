# Development Notes

This page is the entry point for anyone who wants to build KLog from source or contribute code. Pick your platform for detailed setup steps:

* [Building on Linux](Development-Linux)
* [Building on Windows](Development-Windows)
* [Building on macOS](Development-macOS)

## General notes

* KLog is built with **CMake** and **Qt6** (a `qmake`-based build was used historically; CMake is the current supported build system — see the per-OS pages).
* Source: [github.com/ea4k/klog](https://github.com/ea4k/klog).
* Devscripts used for packaging (e.g. [win64-create-package.bat](https://raw.githubusercontent.com/ea4k/klog/master/devscripts/win64-create-package.bat)) live under the `devscripts` folder of the repository.
* If you have suggestions to improve the developer setup or these instructions, please let us know — see [Troubleshooting](Troubleshooting) for how to get in touch.

## Contributing

Patches may be submitted by [forking](https://help.github.com/search/?utf8=%E2%9C%93&q=forking) the KLog repository, making your changes, and opening a [pull request](https://help.github.com/search/?utf8=%E2%9C%93&q=pull+request).

KLog includes tests under the `tests` folder; new functionality should include appropriate tests before it is released.

See [License](License) for licensing and translation contributions.
