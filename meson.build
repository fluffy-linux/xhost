# SPDX-License-Identifier: MIT
#
# Copyright (c) 2026, Oracle and/or its affiliates.
#
# Permission is hereby granted, free of charge, to any person obtaining a
# copy of this software and associated documentation files (the "Software"),
# to deal in the Software without restriction, including without limitation
# the rights to use, copy, modify, merge, publish, distribute, sublicense,
# and/or sell copies of the Software, and to permit persons to whom the
# Software is furnished to do so, subject to the following conditions:
#
# The above copyright notice and this permission notice (including the next
# paragraph) shall be included in all copies or substantial portions of the
# Software.
#
# THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
# IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
# FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL
# THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
# LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
# FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
# DEALINGS IN THE SOFTWARE.
#

project(
  'xhost',
  'c',
  version: '1.0.10',
  license: 'MIT AND ICU',
  license_files: 'COPYING',
  meson_version: '>= 1.1.0',
)

conf = configuration_data()
package_string = ' '.join(meson.project_name(), meson.project_version())
conf.set_quoted('PACKAGE_STRING', package_string)

# Replaces AC_USE_SYSTEM_EXTENSIONS
if host_machine.system() == 'sunos'
    system_extensions = '-D__EXTENSIONS__'
elif host_machine.system() == 'netbsd'
    system_extensions = '-D_OPENBSD_SOURCE'
else
    system_extensions = '-D_GNU_SOURCE'
endif
add_project_arguments(system_extensions, language: ['c'])

cc = meson.get_compiler('c')

# Replacement for XORG_DEFAULT_OPTIONS
if cc.has_argument('-fno-strict-aliasing')
  add_project_arguments('-fno-strict-aliasing', language: 'c')
endif

# Checks for pkg-config packages
# - Both CFLAGS & LIBS needed:
dep_xproto  = dependency('xproto', required: true, version: '>= 7.0.22')
dep_libx11  = dependency('x11', required: true)
dep_libxmuu = dependency('xmuu', required: true)
# - Only CFLAGS needed, not libs:
dep_libxau  = dependency('xau', required: true).partial_dependency(
  compile_args : true, includes: true)
deps = [dep_libxmuu, dep_libx11, dep_xproto, dep_libxau]

dep_libbsd = dependency('libbsd-overlay', required: false)

libs = []

prefix = []

headers_to_check = [
  'sys/types.h',
  'sys/socket.h',       # socket
  'netdb.h',            # gethostbyname, getaddrinfo, getnameinfo
  'netinet/in.h',       # inet_ntop
  'arpa/inet.h',        # inet_ntop
  'string.h',           # strlcpy
  'strings.h',          # strcasecmp
  'rpc/rpc.h',          # authdes_*create
  'rpc/key_prot.h',     # getsecretkey
  'libintl.h',          # gettext
]
foreach h: headers_to_check
  if cc.has_header(h, prefix: prefix)
    prefix += f'#include <@h@>'
  endif
endforeach

funcs_to_check_in_libs = {
# Replacement for library checks in XTRANS_TCP_FLAGS:
# SVR4 & Windows hide these in libraries other than libc
# Solaris merged into libc in 11.4, illumos hasn't yet
  'socket': ['socket', 'ws2_32'],
  'gethostbyname': ['nsl'],
  'getaddrinfo': [],
  'inet_ntop': [],

# Replacement for AC_CHECK_FUNCS call in XTRANS_CONNECTION_FLAGS:
  'strcasecmp': [],
  'strlcpy': ['bsd'],

# Replacement for AC_CHECK_FUNCS calls in XTRANS_SECURE_RPC_FLAGS:
  'authdes_seccreate': [],
  'authdes_create': [],
  'getsecretkey': ['rpcsvc'],

# Checks for library functions specific to xhost
  'getnameinfo': [],
  'gettext': ['intl'],
}

# Replacement for AC_SEARCH_LIBS
foreach f, libs_to_check: funcs_to_check_in_libs
  has_func = cc.has_function(f, args: system_extensions, dependencies: libs,
                             prefix: prefix)
  if not has_func
    foreach l:  libs_to_check
      if l == 'bsd'
        lib = dep_libbsd
      else
        lib = cc.find_library(l, required: false)
      endif
      if lib.found()
        has_func = cc.has_function(f, args: system_extensions,
                                   dependencies: [libs, lib], prefix: prefix)
        if has_func
          libs += lib
          break
        endif
      endif
    endforeach
  endif
  have_f_name = 'HAVE_' + f.to_upper().underscorify()
  conf.set(have_f_name, has_func ? '1' : false,
    description: f'Define to 1 if you have the \'@f@\' function.')
  set_variable(have_f_name, has_func)
endforeach

deps += libs

# Replacement for the rest of XTRANS_CONNECTION_FLAGS
enable_unixconn = get_option('unix-transport').disable_auto_if(host_machine.system() == 'windows').allowed()
conf.set(
  'UNIXCONN',
  enable_unixconn ? '1' : false,
  description: 'Support UNIX socket connections',
)
summary('unix-transport', enable_unixconn)

enable_tcpconn = get_option('tcp-transport').allowed()
conf.set(
  'TCPCONN',
  enable_tcpconn ? '1' : false,
  description: 'Support TCP socket connections',
)
summary('tcp-transport', enable_tcpconn)

enable_localconn = get_option('local-transport').disable_auto_if(host_machine.system() != 'sunos').allowed()
conf.set(
  'LOCALCONN',
  enable_localconn ? '1' : false,
  description: 'Support os-specific local connections',
)
summary('local-transport', enable_localconn)

enable_ipv6 = get_option('ipv6').disable_auto_if(not HAVE_GETADDRINFO).allowed()
conf.set(
  'IPv6',
  enable_ipv6 ? '1' : false,
  description: 'Support IPv6 for TCP connections',
)
summary('ipv6', enable_ipv6)

# 4.3BSD-Reno added a new member to struct sockaddr_in
conf.set(
  'BSD44SOCKETS',
  cc.has_member(
     'struct sockaddr_in', 'sin_len',
     args: system_extensions,
     prefix: ['#include <sys/types.h>', '#include <sys/socket.h>',
              '#include <netinet/in.h>'],
  )  ? '1' : false,
  description: 'Define to 1 if "struct sockaddr_in" has a "sin_len" member',
)
# POSIX.1g changed the type of pointer passed to getsockname/getpeername/etc.
# and added a type defined to be large enough to hold any sockaddr format.
conf.set(
  'HAVE_SOCKLEN_T',
  cc.has_type('socklen_t', args: system_extensions,
              prefix: '#include <sys/socket.h>') ? '1' : false,
  description: 'Define to 1 if the system has the type \'socklen_t\'.',
)
conf.set(
  'HAVE_STRUCT_SOCKADDR_STORAGE',
  cc.has_type('struct sockaddr_storage', args: system_extensions,
              prefix: '#include <sys/socket.h>')
    ? '1' : false,
    description:
      'Define to 1 if the system has the type \'struct sockaddr_storage\'.',
)

# Replacement for Secure RPC detection macro from xtrans.m4
found_secure_rpc = HAVE_AUTHDES_CREATE or HAVE_AUTHDES_SECCREATE
enable_secure_rpc = get_option('secure-rpc').disable_auto_if(not found_secure_rpc).allowed()
conf.set(
  'SECURE_RPC',
  enable_secure_rpc ? '1' : false,
  description: 'Support Secure RPC ("SUN-DES-1") authentication for X11 clients',
)
summary('secure-rpc', enable_secure_rpc)

# Internationalization & localization support
use_gettext = HAVE_GETTEXT
conf.set('USE_GETTEXT', use_gettext ? 1 : false,
         description: 'Define to 1 if you want to use the gettext() function.')
summary('Use gettext', use_gettext)

# where to install localized messages
localedir = get_option('prefix') / get_option('localedir')
conf.set_quoted('LOCALEDIR', localedir)

subdir('po')

config_h = configure_file(output: 'config.h', configuration: conf)
add_project_arguments('-DHAVE_CONFIG_H', language: ['c'])

executable(
  'xhost',
  [config_h, 'xhost.c'],
  dependencies: deps,
  install: true,
)

# Man page
prog_sed = find_program('sed')

custom_target(
  'xhost.man',
  input: 'man/xhost.man',
  output: 'xhost.1',
  command: [
    prog_sed,
    '-e', f's/__xorgversion__/"@package_string@" "X Version 11"/',
    '-e', 's/__appmansuffix__/1/g',
    '-e', 's/__libmansuffix__/3/g',
    '-e', 's/__miscmansuffix__/7/g',
    '@INPUT@',
  ],
  capture: true,
  install: true,
  install_dir: get_option('mandir') / 'man1',
  install_tag: 'man',
)
