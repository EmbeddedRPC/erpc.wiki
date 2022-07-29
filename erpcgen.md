# Create and use the eRPC generator

This chapter describes how to get and use the eRPC generator (_erpcgen_), a tool that generates the shim code for a server and client side.

The generated shim code handles marshalling and unmarshalling a request. After unmarshalling, on the server side, the shim code implements a function call to the appropriate function (based on the request). An IDL (interface definition language) is used to tell the generator tool about data types and RPC services.

## Pre-generated eRPC generator tool

The tool can be found on [eRPC releases](https://github.com/EmbeddedRPC/erpc/releases) section on github page.

### Edge releases

Edge releases can by found on eRPC CircleCI webpage [https://app.circleci.com/pipelines/github/EmbeddedRPC/erpc](https://app.circleci.com/pipelines/github/EmbeddedRPC/erpc). Choose build of interest, then platform target and choose ARTIFACTS tab. Here you can find binary application from chosen build.

## How to create an eRPC generator tool

* The _erpcgen_ source files are located in the [erpc/erpcgen/src](https://github.com/EmbeddedRPC/erpc/tree/develop/erpcgen/src) directory.
* On the Windows operating system, users can use Visual Studio Express 2017 or higher (steps for using Visual Studio are in the [erpc/erpcgen/VisualStudio_v14/readme_erpcgen.txt](https://github.com/EmbeddedRPC/erpc/blob/develop/erpcgen/VisualStudio_v14/readme_erpcgen.txt) file). Partially mingw build is supported too. For both tools the dependencies can be installed using [erpc/install_dependencies.ps1](https://github.com/EmbeddedRPC/erpc/blob/develop/install_dependencies.ps1) script.
* To build the _erpcgen_ application on Linux OS or macOS the dependencies can be installed by [erpc/install_dependencies.sh](https://github.com/EmbeddedRPC/erpc/blob/develop/install_dependencies.sh) script
* Command to build the app from [erpc/](https://github.com/EmbeddedRPC/erpc/tree/develop) directory:
  * Linux OS or macOS:

  ```bash
  make erpcgen
  ```

  * Windows mingw:

  ```bash
  .\mingw64\bin\mingw32-make erpcgen
  ```

The output _erpcgen_ application is located in the ``erpc/Release/<os_type>/erpcgen/`` folder. The ``<os_type>`` is set automatically, based on which build system is used.

## How to use an eRPC generator tool

When the _erpcgen_ application is available, you can run it from the command line using the appropriate command line options.

### _erpcgen_ command line options

* ``-?`` or ``—help`` - Shows supported commands
* ``-V`` or ``—version`` - Displays tool version
* ``-o <filePath>`` or ``—output<filePath>`` - Sets output directory path prefix
* ``-v`` or ``—verbose``
  * When the verbose option is **not used**, it prints only warnings and errors.
  * When the verbose option is **used once**, it prints standard output information.
  * When the verbose option is **used twice or more**, it prints debugging information.
* ``-I <filePath>`` or ``—path <filePath>`` - Add search path for imports
* ``-g <language>`` or ``—generate <language>`` - Select the output language (default is C). Language can be `c` (for C) or `py` (for python).

The easiest way to use the eRPC generator is:

```bash
erpcgen <fileName>
```

Example:

```bash
erpcgen MyFirstErpcApp.erpc
```

If the IDL file is placed in a different directory than the eRPC generator application, and the requested output directory is also in different directory, then the following example can help set all the options and paths correctly in this case:

```bash
erpcgen –I <filePathToIDL> -o <filePathToErpcOutput> <fileName>
```

Example:

```bash
erpcgen –I MyProject/MyFirstErpcAppIDL –o MyProject/MyFirstErpcAppErpc MyFirstErpcApp.erpc
```

The IDL file can contains annotations data that controls how output files are generated. Also see section [Annotations](IDL-Reference#annotations).
