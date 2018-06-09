# Using python 3
For some reason, pyinstaller refuses to read in the universal CRT dlls on Windows 10.
These are a required dependency of python 3, and so I can't get Updater to compile into a single binary (using pyinstaller) on Windows.
For reference, see the [issue on pyinstaller's github](https://github.com/pyinstaller/pyinstaller/issues/1566).
The work-around for now is to just install on a machine using python 2.7.