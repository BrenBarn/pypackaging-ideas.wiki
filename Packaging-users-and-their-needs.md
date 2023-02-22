Who are the people who use the Python packaging system and what do they need it to do?

- [X] This list is currently of limited use because BrenBarn has no idea what he's talking about :-)

### "Casual user"
#### e.g., hobbyist, student

* Needs to install packages that other people have written
* May need to have multiple environments to manage different combinations of packages for different projects
* Often working on a hodgepodge of code that is not coherently organized into "projects" (e.g., a bunch of at-best-loosely-related scripts in one directory)
* May not want to think about the existence of any language other than Python
** For instance, may happily use libraries that have a C component but has no interest in ever using or needing to know anything about C.
* Has no intention of their code being of use to the public at large.  Has no need to package code for others to use.  May want to share code though back channels (e.g., a Github repo they tell their friends about).

### "Non-developer serious user"
#### e.g., researcher, data scientist, slightly-more-techie-than-average person using Python to help out with job tasks although their job description doesn't involve Python

All of the above, and/but. . .

* May want to share code in a more systematic way.  This may still not be public (e.g., only share with colleagues/collaborators), but may want to have an *easy* way to "take all the code I've got here and package it up into a file that I can send someone else so they can use it".

### Developer
#### e.g., someone working on code that needs to be shared on a large scale

All of the above, and/but. . .

* May want to publish code to a public place so that others can install it from that place.
* May want to publish code that includes non-Python components (e.g., C extension)
** May want to do this in a way that others can install it and have it work without needing to know anything about the technical details of how those non-Python components are implemented (e.g., consumers of the code should not need to have a C compiler)
* May want to distribute an application rather than a library
** intention is that users need not have Python installed, or if they do, the application should not interfere with that install
* May want to use Python to deploy something like a web app

### Distro/deployment maintainer
#### e.g., sysadmin at a large organization, Linux distro maintainer, developer of curated Python distributions (like Anaconda)

* In many cases, will not be using off-the-shelf installation tools
** because they are repackaging software to work with their own installation tool (e.g., apt)