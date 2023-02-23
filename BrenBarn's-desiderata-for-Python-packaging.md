Some opinions on how things ought to be.  Note that practical reality is at most a secondary concern here.  :-)  The idea is to start with what we want and then work backwards to what can be achieved.

### Manager-first

It is better to have the "top-level" entry point for working with Python be a tool that manages Python along with other things, rather than have Python-internal tools that manage only Python-internal things.  That is, when someone "downloads/installs Python", the result of that should not be a setup where they interact directly with the Python interpreter, but one where they interact via some kind of manager that does some negotiation to determine "which Python" is to be used.

This is better because. . .

1. It is often necessary to be concerned with the version of Python itself, and this cannot be done consistently if Python is doing the managing.  (It means, e.g., that you can't specify the Python version as a dependency in the same way that you can specify the versions of libraries.)

2. It is often necessary to be concerned with non-Python dependencies (e.g., C libraries) of Python code.  Using a unified workflow for managing these ensures that the Python code cannot become out of sync with non-Python dependencies that have to managed with some other tool.  It also prevents needless duplication (e.g., multiple Python wheels bundling the same C library because there is no way for them to depend directly on that library).

### Applications

This manager should include a way to install self-contained applications.  By "self-contained" I mean that the application's specification of its dependencies is exhaustive; it is intended to operate in an environment that contains only the libraries the app needs for itself.  Typical examples are GUI programs intended for interactive use by humans.  There should be an easy way to install such an app into a new environment, while exposing entry points directly to the OS, so that users can run the app without "going through" Python or the environment manager, but still get the benefits of having the app run its clean custom environment.

### "Cold storage" vs "installable packages"

We should separate the notion of a repository of *code* from that of a repository of *installable packages*.

It may be useful to have a free-for-all repository where authors can upload anything they feel like sharing with the world, with minimal monitoring (e.g., only to ensure the contents are legal and non-malicious).  This can include irredeemably broken things --- code with no metadata, with inconsistent metadata, with dependencies on nonexistent packages, with syntax errors, and so on.  But it can still serve as "cold storage" for those who want to see what is out there and perhaps make some broken things work.

What is not useful is to have that repository connected to and searched by an installation tool (like pip).  There is no value in being able to type "pip install blah" if there is no hope of blah ever successfully installing.  In order to be available for installation, a package should undergo some minimal level of "curation" to ensure it is at least theoretically possible for it to work.

### Measure twice, cut once

A unified Python packaging experience that ends the pain currently faced by users will not be achieved by applying isolated tweaks and fixes to existing systems.  In fact, doing so in many cases makes the situation worse, because these tweaks add new wrinkles and complications on top of all the existing ones.  Instead, a holistic view is necessary.  We need to think about all the dimensions of the goals for Python packaging, and then try to move toward them.

This doesn't mean that the actual change that happens has to be destructive.  It's possible that the goals can be achieved through incremental changes, or at least through a careful process of gradual deprecation.  The point is rather that each proposed change needs to be considered in view of how it fits into an overall goal and direction, rather than just in terms of its marginal benefits relative to the current situation.  In other words, changes should be made not just when they make the packaging world better than it is now, but only when they bring us closer (even if incrementally) to the best way that world can be.