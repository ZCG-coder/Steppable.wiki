# Building Steppable (`build.py`)

On platforms where Python is available, you can use the `build.py` script to build Steppable. It is a simple script that
can replace the need for CMake, Make, and other build tools.

> [!WARNING]
>
> - The `build.py` script is still in development. It may not work as expected.
> - This feature is only available on the `develop` branch. For its status, see pull request [#12](https://github.com/ZCG-coder/Steppable/pull/12).

## Get Started

To get started, you would need:

| Software                                   | Purpose      | Alternatives            | Required? |
| ------------------------------------------ | ------------ | ----------------------- | --------- |
| [LLVM Clang](https://clang.llvm.org)       | C++ Compiler | GCC, MSVC...            | **YES**   |
| [Python](https://python.org)               | Building     | None                    | **YES**   |
| [Git](https://git-scm.org)                 | Downloading  | Download as Zip         | NO        |

First, **clone the repository** using the command:

```console
$ git clone https://github.com/ZCG-coder/Steppable.git
Cloning into Steppable
...
```

For more information on getting the source code, see [Getting the Source Code](Getting-the-Source.md).

Then, invoke Python to run the build script:

```console
$ python build.py
[1/5|20%] Building add.cpp.o
...
```

The script will generate a new directory called `Steppable.build`, structured as follows:

```plaintext
Steppable.build
├── bin -- Executables.
│   ├── ...
├── lib -- Library files.
│   ├── libbase.a
│   ├── libcalc.a
│   └── libutil.a
├── obj.temp -- Temporary object files, generated during the compilation.
│   ├── base.build
│   │   ├── ...
│   ├── calc.build
│   │   ├── ...
│   └── ...
├── status.json -- Cache values for the build.
└── status.log -- Build log.
```
