# Compile new SVF using SVF-example
Open [SVF-Example](https://github.com/SVF-tools/SVF-example) directory:
```
cd ~/svf/SVF-example
```
Export environment variables to be able to compile SVF-example:
```
export SVF_DIR=/home/ubuntu/svf/svf-lib
export LLVM_DIR=/home/ubuntu/llvm-clang/10/clang+llvm-10.0.0-x86_64-linux-gnu-ubuntu-18.04/
```
cmake the project (cmake -DCMAKE_BUILD_TYPE=Debug . for debug build)
```
cmake .
```
```
make
```

# **Generate Analysis using Custom Backend (powered by SVF-Example & WebSVF-backend)**

Generate the bitcode file for your program or project using clang (for a single .c file) or using wllvm's extract-bc command (for an entire C/C++ project) then run the following command from the same directory as the .bc file or specify the directory of the .bc file. 
You must compile you're own _svf-ex_ executable/binary using the [SVF-example](https://github.com/SVF-tools/SVF-example) then specify the path to that executable using the '--custom-backend' option of the create-analysis command so the _create-analysis_ command will use the newly created svf-ex binary/executable to generate the analysis instead of the default svf-ex created using [SVF-example](https://github.com/SVF-tools/SVF-example).

```
create-analysis --custom-backend path-to-backend-executable
```

## Options

### **`--custom-backend path-to-backend-executable`**:

If you have developed a custom backend for detecting memory leaks using the  [SVF Example](https://github.com/SVF-tools/SVF-example), you can specify the path to that executable using the --custom-backend option so that your new backend is used for generating the Bug Report instead of the default SVF backend bundled with WebSVF.

### **`-d bc-file-directory`** or **`--dir bc-file-directory`** (Optional):

Where `-d` or `--dir` flags indicate that the user wants to provide a path for the directory/folder containing the LLVM Bitcode (.bc) files. The `-d` flag is used cannot be left empty, it must be provided with a directory or the command will fail. If no `-d` flag is specified then the path for the directory containing the .bc files is assumed to be the current working directory from the terminal.

## Editing the SVF-example after installing WebSVF using WebSVF-backend

If you followed the steps to install WebSVF using the WebSVF-backend. You will find a directory called svf in your home directory (_~/svf_). This directory contains 3 components:

- _**svf-ex**_ binary/executable (_~/svf/svf-ex_), built using the unmodified [SVF-example](https://github.com/SVF-tools/SVF-example)
- A directory called **_svf-lib_** (_~/svf/svf-lib/_) which contains the [SVF](https://github.com/SVF-tools/SVF) library for static code analysis, which can be used to build custom code analysis programs like [SVF-example](https://github.com/SVF-tools/SVF-example), which used this library by specifying the path to this directory in the SVF_DIR environment variable (-DSVF_DIR=path_to_svf-lib_directory).
- A directory called _**SVF-example**_ (_~/svf/SVF-example/_) which is cloned from the GitHub Repository [SVF-example](https://github.com/SVF-tools/SVF-example). Using the SVF-example code as a template, you can create your own customized static analysis program to replace the _svf-ex_ binary/executable used by WebSVF to perform its backend analysis

## Replacing the svf-ex executable used by WebSVF

