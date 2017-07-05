VProfiler is a profiler built to examine the predictability of a system.  It can analyze a software system and attempts to determine the root causes of variance within that system.  Through an abstraction termed a variance tree, VProfiler iteratively examines deeper and deeper nodes within a system's call graph.  This results in VProfiler's ability to attribute variance to specific sections of a codebase, allowing engineers to determine the root cause of predictability issues within their system.

## Requirements
* Linux
* Clang
* g++ 4.9+
* Python 2.7+
* Boost

File `python_deps` contains a list of python packages required by VProfiler. Use your favorite package manager to install them.

Clang can be a bit difficult to install.  For help installing Clang, please refer to this [Clang installation guide](https://clang.llvm.org/get_started.html). You can also find more detailed articles about Clang installation and troubleshooting like [this](http://btorpey.github.io/blog/2015/01/02/building-clang/) from the web.

## Installation
To install VProfiler, run the following:
```
cd vprofiler
make
sudo make install`
```

If you'd like to install VProfiler to a directory besides <install_prefix>/bin instead of /usr/local/bin, run the following instead of `sudo make install`:

`sudo make install INSTALL_PREFIX=<your_install_prefix>`

## User Guide
For a guide on VProfiler usage, please visit our [user guide](https://github.com/mozafari/vprofiler/wiki/User-Guide).

## Acknowledgements
VProfiler is being developed within Barzan Mozafari's lab at the University of Michigan.  This work in part supported by National Science Foundation (grants 1544844, 1629397, and 1553169).