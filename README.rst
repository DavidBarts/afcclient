afcclient
=========

Introduction
------------

This is based on the ``afcclient`` example included with
`libimobiledevice <https://github.com/libimobiledevice/libimobiledevice>`_.

My main focus is to make ``afcclient`` more useful for scripting:

* Add ``-p`` (preserve mtime) option to ``get`` and ``put`` subcommands.
* All errors go to stderr, identified with program name, per POSIX convention.
* Always exit with a nonzero status on error.
* Detect I/O redirection and disable readline if so, to facilitate scripting.
* Detect EOF on standard input and exit, again to facilitate scripting.
* Explicitly detect and report all out of memory conditions.

Notes:

* I don’t have access to a Windows system, so I was unable to do any testing on Windows.
* My Linux (Ubuntu 24 LTS) access is limited to a virtual host in the cloud, so while I was able to confirm it will build, I am not able to connect my iPhone and verify that it runs properly on Linux.
* There seems to be a bug in the configuration system that stops readline from being properly detected and linked in; I did not attempt to address it (my feeling is there's enough changes here already).
* Glitches in the build scripts (pre-existing from libimobiledevice ones) seem to prevent readline from being recognized and enabled.

Installing
----------

In order to build this version of afcclient, libimobiledevice 1.4.0 or
greater (and all prerequisites thereof) are required. Many package
managers do not have a current version of this package; if so, you will
have to build a current libimobiledevice from source (see the link under
*Introduction* above).

Once you have the necessary prerequisites, building and installing is quite simple::

    ./autogen.sh
    make
    sudo make install

The ``autogen.sh`` script supports the normal ``./configure`` options, e.g.::

    ./autogen.sh --prefix=/opt/local --enable-debug
