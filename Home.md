Nvi2 is a multibyte fork of the BSD-licensed nvi editor.

Nvi2 is under active development, and is not stable enough to present in the FreeBSD base system. If you are interested, you can try to apply the following patch to your base system code tree:

FreeBSD-current: http://students.cs.niu.edu/~z1565938/distfiles/nvi2-freebsd-2011-12-07.diff.gz

  ** This patch does no remove usr.bin/vi/port.h; remove it by hand please.

  Compile it with ``make WITH_ICONV=1`` under usr.bin/vi
  
  FreeBSD-stable users can spam me for a ``usr.bin/vi/Makefile`` which uses the libiconv in ports.

You can try it with ``./nvi``, or use ``make install`` to replace the existing vi with this. If you are editing a file which is not UTF-8/UTF-16 and does not fit your locale, please ``:set fileencoding=XXX`` explicitly in the nvi editor.

If you find any problem, any unsuitable/POSIX-incompatible behavior in nvi2, please creates an issue here. As Keith said, "This software is several years old and is the product of many folks' work". Your efforts make nvi2.

:Author: Zhihao Yuan
:Email: lichray@gmail.com