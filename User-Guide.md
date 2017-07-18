Table of Contents
=================

* [General Architecture](#general-architecture)
* [Preparations for VProfiler](#using-vprofiler)
    * [Instrumenting Your Synchronization Calls](#instrumenting-your-synchronization-calls)
    * [Annotating Your Source Code](#annotating-your-source-code)
    * [Compiling and Running Experiments](#compiling-and-running-experiments)
    * [Generating compile_commands.json](#generating-compile_commandsjson)
* [VProfiler Usage](#vprofiler-usage)
* [Limitations](#limitations)

## General Architecture
VProfiler's codebase has two distinct components.  First, VProfiler instruments your code and adds calls to enable tracking of latency throughout your system.  Second, VProfiler runs post processing on the logs produced by the instrumented code to build a variance tree.  The post processing selects the top k nodes within the variance tree contributing to variance in the system and returns them to the user.  If the user deems these k nodes not specific enough, VProfiler then instruments a function chosen by the user which is farther down in the call graph than the one currently picked.  VProfiler iterates through this process until the user determines the results appropriate.

## Preparations for VProfiler
### Instrumenting Your Synchronization Calls

To properly construct the variance tree, VProfiler instruments all synchronization functions.  To allow VProfiler to do this, you must construct a text file with one synchronization function per line laid out as follows:

`<fully qualified function name> <function type>`

Here, `<fully qualified function name>` is the fully qualified function name and `<function type>` is the type of synchronization function this function is.  `<function type>` may take one of the following values:

|  Function Type  |
|-----------------|
| MUTEX_LOCK      |
| MUTEX_UNLOCK    |
| CV_WAIT         |
| CV_SIGNAL       |
| CV_BROADCAST    |
| QUEUE_ENQUEUE   |
| QUEUE_DEQUEUE   |
| MESSAGE_SEND    |
| MESSAGE_RECEIVE |

An example of such a file can be found in the `examples/` directory.

VProfiler uses clang's libtooling to instrument code. To instrument the source code properly, VProfiler must know the compilation options used for each file in the source tree.  The mechanism it uses for this is a compilation database represented by a `compile_commands.json` file.  This file details exactly how each file is compiled in the source tree so that VProfiler can instrument exactly what the compiler sees at compile time of the user's system.  To use VProfiler, then, the user must generate a `compile_commands.json` file for their application.  A guide on how to create `compile_commands.json` can be found later in the usage guide.

You may then run the following the instrument the synchronization functions.

```
vprofiler --annotate -p [synchronization_function_file] -s [source_directory] -c [compilation_db_file]
```

After finishing annotation, VProfiler generates a folder `vprof_files` under the current directory with four files, `trace_tool.h`, `trace_tool.cc`, `VProfEventWrappers.cc` and `VProfEventWrappers.h`. These files need to be integrated into the application's source tree. The `.cc` files need to be compiled and linked into the final binary for VProfiler to work. Noe that `trace_tool.cc` requires a compiler that supports c++ 11 standard. The `.h` files, on the other hand, need to be put in directories where they can be simply included from anywhere in the code by using `#include "trace_tool.h"` and `#include "VProfEventWrappers.h"`, respectively.

### Annotating Your Source Code
To tell VProfiler what you define as a transaction, you must annotate your source code.  To mark the beginning of a transaction, add a call to `SESSION_START(siid)` where `siid` is a unique string representing the ID of the current semantic interval.  If a thread begins working on the behalf of a specific semantic interval, add a call to `SWITCH_SI(siid)` where `siid` is the string ID of the semantic interval the thread is switching to work on behalf of.  Finally, when a transaction ends, add a call to `SESSION_END(success)` where success is 1 if the transaction was successful and 0 otherwise. All failed semantic intervals will be excluded from computation of latency variance. These functions defined in file `trace_tool.h` so include this header in files using these functions.

### Compiling and Running Experiments
While it can instrument the code base, VProfiler is unable to recompile your source tree and run experiments automatically.  Therefore, to run VProfiler in one shot, you must provide VProfiler with a script to rebuild your source tree after instrumentation and to run experiments after recompilation.

### Generating compile_commands.json
There are a number of options for generating `compile_commands.json`.  If you are using cmake, add **-DCMAKE_EXPORT_COMPILE_COMMANDS=on** to the command you usually run cmake with.  If you are using a build system besides cmake, look at [Bear](https://github.com/rizsotto/Bear), a system for generating `compile_commands.json` with various build systems.

## VProfiler Usage
Here is a list of parameters that VProfiler takes in:

| Option                      | Significance                                                                                                                                                                            |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| -b, --build_script          | The path to the script which will automatically recompile your source tree.                                                                                                             |
| -e, --run_script            | The path to the script which will automatically run your experiments and download their results                                                                                         |
| -s, --source_dir            | This is the root of your source tree.                                                               |
| -p, --parallelism_functions | This is the path to the text file as described in section "Instrumenting Your Synchronization Calls".                                                                                   |
| -c, --compilation_db        | This is the path to the generated compilation database file.                                                                                                                            |
| -t, --target_func           | This is the function that encapsulates the execution of semantic intervals in the application.                                                                                 |
| -k                          | The number of functions VProfiler reports in each iteration.                                                                                                                                          |
| -r, --root_funcs            | A list of **comma separated** entry functions for all threads in the application. This should only be used when `target_func` cannot be determined, e.g., in event-based systems where not any single function encapsulates the execution of semantic intervals.             |

Note that whenever a function name is needed, the format of the name should be:

`[fully_qualified_name]|[arg1_name]|[arg2_name]|...`

Then, vprofiler can be run like so if there exists a target function:

```
vprofiler -b [build_script_path] -r [run_script_path] -s <source_dir_path> -c <path_to_compilation_db> -t [target_func] -k <num_factors_to_select>
```

or like this if there is no such target function:

```
vprofiler -b [build_script_path] -r [run_script_path] -s <source_dir_path> -c <path_to_compilation_db> -r [root_funcs] -k <num_factors_to_select>
```

## Limitations
Due to limitations of Clang libtool, VProfiler is unable to handle function calls with templated class objects as arguments. Also, currently VProfiler does not provide support to application that uses function pointers. In such cases, VProfiler will not be able to automatically resolve which function is actually invoked.

VProfiler currently supports only applications written in C/C++. Also, it does not support semantic intervals involving multiple nodes in distributed systems.

