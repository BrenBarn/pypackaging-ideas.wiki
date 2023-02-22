To distribute a Python library, a user needs:

1. the code
    1. which may include non-Python components
2. some way to specify dependencies (and perhaps other metadata)
3. a tool to bundle the code with the metadata
    1. and maybe also do something else (e.g., compile C extensions and bundle the binaries instead of the source)
4. a place to send that bundle so someone else can get it
    1. this may be public or non-public

There is an important difference between just distributing the code and distributing the library *for installation*.  For just distributing the code, the "bundling tool" may just be git, and the "place to send it" may just be github.  For distributing the library for installation, often there will be some more detailed needs (e.g., specifying the dependencies by reference to some well-known namespace like PyPI or conda-forge so that they can be automatically installed).

To install a Python library, a user needs:

1. a place to get the code ("source")
2. an environment in which to install it ("target")
    3. (there is always an environment, although that may just be "the system Python")
3. a tool that will install it ("tool")

Likewise there is a difference between getting the code and *installing* the library.  Someone packaging Python code into some kind of distro may not need or want to use an existing installation tool, because part of what they want to do is adapt the Python code into a different set of install tools (e.g., apt).

