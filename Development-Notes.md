# MS Windows development environment.

Check the [win64-create-package.bat](https://raw.githubusercontent.com/ea4k/klog/master/devscripts/win64-create-package.bat) file. It will help you to setup the dev environment.
If you have any suggestion to the dev environment, please let us know, we are open to any improvement.

## Requirements
1. Install [Qt 5.15.12](https://www.qt.io/download-open-source) for Windows. Qt6 is still not tested for KLog.
2. Install latest stable [Hamlib](http://hamlib.sourceforge.net/).
3. Install the binaries for [OpenSSL 1.1.1](https://wiki.openssl.org/index.php/Binaries) 

Create a directory tree like the following (notice that "Documentos" means "Documents" in Spanish, you don't need to create the folder "Documentos", just use your normal Documents folder in your system:

<img width="132" alt="win-devel-tree" src="https://github.com/ea4k/klog/assets/29511627/c62de406-a32e-4f2e-aa7d-9a8b681991cc">

Copy the DLL files of the openssl you installed before in the openssl folder.

