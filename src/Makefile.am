AM_CPPFLAGS = \
	-I$(top_srcdir)/include \
	-I$(top_srcdir)

AM_CFLAGS = \
	$(GLOBAL_CFLAGS) \
	$(ssl_lib_CFLAGS) \
	$(libplist_CFLAGS) \
	$(LFS_CFLAGS)

AM_LDFLAGS = \
	$(libplist_LIBS)

bin_PROGRAMS = \
	afcclient

afcclient_SOURCES = afcclient.c
afcclient_CFLAGS = $(AM_CFLAGS) $(limd_glue_CFLAGS)
afcclient_LDFLAGS = $(AM_LDFLAGS) $(limd_glue_LIBS)
if HAVE_READLINE
  afcclient_CFLAGS += $(readline_CFLAGS)
  afcclient_LDFLAGS += $(readline_LIBS)
endif
afcclient_LDADD = $(top_builddir)/src/libimobiledevice-1.0.la $(limd_glue_LIBS)
