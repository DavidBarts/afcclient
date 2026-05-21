afcclient
=========

Introduction
------------

This is based on the afcclient example included with
`libimobiledevice <https://github.com/libimobiledevice/libimobiledevice>`_.

My main focus is to make afcclient more useful for scripting:

* Add ``-p`` (preserve mtime) option to get and put subcommands.
* All errors go to stderr, identified with program name, per POSIX convention.
* Always exit with a nonzero status on error.
* Detect I/O redirection and disable readline if so, to facilitate scripting.
* Detect EOF on standard input and exit, again to facilitate scripting.
* Explicitly detect and report all out of memory conditions.

Notes:

* I don’t have access to a Windows system, so I was unable to do any testing on Windows.
* My Linux (Ubuntu 24 LTS) access is limited to a virtual host in the cloud, so while I was able to confirm it will build, I am not able to connect my iPhone and verify that it runs properly on Linux.
* There seems to be a bug in the configuration system that stops readline from being properly detected and linked in; I did not attempt to address it (my feeling is there's enough changes here already).

Installing
----------

This section is under construction.
