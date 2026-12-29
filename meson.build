# Maintainer: Perry Werneck <perry.werneck@gmail.com>

# SPDX-License-Identifier: LGPL-3.0-or-later 

# Copyright (C) 2024 Perry Werneck <perry.werneck@gmail.com>
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU Lesser General Public License as published
# by the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU Lesser General Public License
# along with this program.  If not, see <https://www.gnu.org/licenses/>.

project(
	'udjat', 
	['cpp'],
	version: '3.0.0',
	default_options : [
    'c_std=c11', 
    'cpp_std=c++17', 
    'buildtype=release', 
    'default_library=shared',
  ],
	license: 'GPL-3.0-or-later',
)

module_build=20260611
project_description = 'UDJat core library'
product_name = get_option('product_name')
product_domain = get_option('product_domain')
product_title = get_option('product_title')
library_type = get_option('default_library')  # 'shared', 'static', or 'both'

if library_type == 'both'
  error('This project does not support -Ddefault_library=both. Use static or shared.')
endif

cxx = meson.get_compiler('cpp')

lib_src = []

#
# Versioning
#
pkg_version = meson.project_version()
version_array = pkg_version.split('.')
pkg_major_version = version_array[0].to_int()
pkg_minor_version = version_array[1].to_int()
pkg_micro_version = version_array[2].to_int()

libversion = '@0@.@1@'.format(pkg_major_version,pkg_minor_version)

app_conf = configuration_data()
app_conf.set_quoted('PACKAGE_NAME', meson.project_name())
app_conf.set_quoted('PACKAGE_VERSION', meson.project_version())
app_conf.set_quoted('PACKAGE_DESCRIPTION', project_description)
app_conf.set('PACKAGE_VERSION_MAJOR', pkg_major_version)
app_conf.set('PACKAGE_VERSION_MINOR', pkg_minor_version)
app_conf.set('PACKAGE_VERSION_MICRO', pkg_micro_version)
app_conf.set('MINIMAL_MODULE_BUILD', module_build)
#app_conf.set('LEGACY_CMDLINE_PARSER', 1)

#
# i18n
#
subdir('po')

#
# Dependencies
#
required_libs = [ ]
extra_libs = [ ]

cmake = import('cmake')

iconv = dependency('iconv')
intl = dependency('intl', required: false)
dbus = dependency('dbus-1', required: false, static: false)
dl = cxx.find_library('dl', required: false)
threads = dependency('threads')

# OpenSSL
openssl = dependency('OpenSSL', required: false)
if not openssl.found()
  openssl = dependency('openssl', required: false)
endif

private_libs = [
  openssl
]

extra_libs += [
  intl,
  iconv,
  dl,
  threads,
] 

# VMDETECT (optional)
if get_option('enable_vmdetect')
  message('VMDETECT support is enabled.')
  vmdetect = dependency(
    'vmdetect', 
    method : 'pkg-config',
    required: false,
    default_options: ['default_library=static'],
  )
  if(vmdetect.found()) 
    app_conf.set('HAVE_VMDETECT', 1)
    private_libs += [
      vmdetect,
    ]
  else
    vmdetect_s = dependency(
        'vmdetect',
        required: false,
        fallback: [ 'vmdetect' ],
        default_options: ['default_library=static']  
    ) 
    if vmdetect_s.found()
      app_conf.set('HAVE_VMDETECT', 1)
      extra_libs += [ vmdetect_s ]
    endif
  endif
else  
  message('VMDETECT support is disabled.')
endif

# DMIGET (optional)
if get_option('enable_dmiget')
  message('DMIGET support is enabled.')
  dmiget = dependency(
    'dmiget', 
    method : 'pkg-config',
    required: false,
    default_options: ['default_library=static'],
  )
  if dmiget.found() 
    app_conf.set('HAVE_SMBIOS', 1)
    private_libs += [
      dmiget,
    ]
  else
    dmiget_s = dependency(
        'dmiget',
        required: false,
        fallback: [ 'dmiget' ],
        default_options: ['default_library=static']    
    ) 
    if dmiget_s.found()
      app_conf.set('HAVE_SMBIOS', 1)
      extra_libs += [ dmiget_s ]  
    endif
  endif
else
  message('DMIGET support is disabled.')
endif

# PUGIXML
if get_option('enable_pugixml')

  message('PUGIXML support is enabled.')
  app_conf.set('HAVE_PUGIXML', 1)

  lib_src += [
    'src/library/tools/pugixml/document.cc',
    'src/library/tools/pugixml/attribute.cc',
    'src/library/tools/pugixml/misc.cc',
    'src/library/tools/pugixml/load.cc',
    'src/library/tools/pugixml/node.cc',
  ]
  
  pugixml = dependency( 
    'pugixml',
    method : 'pkg-config',
    required: false,
  )

  if pugixml.found()
    required_libs += [
      pugixml,
    ]
  else

    # Configure the CMake project with explicit build options
    pugixml_opts = cmake.subproject_options()
    pugixml_opts.add_cmake_defines({
      'BUILD_SHARED_LIBS': 'OFF',
      'CMAKE_BUILD_TYPE': 'Release',
      'CMAKE_POSITION_INDEPENDENT_CODE': 'ON',
    })

    # Initialize subproject and pull the target
    pugixml_sub = cmake.subproject(
      'pugixml', 
      options: pugixml_opts
    )

    extra_libs += [ pugixml_sub.dependency('pugixml-static') ]

  endif

else
  message('PUGIXML support is disabled.')
endif

# URIPARSER
uriparser = dependency(
  'liburiparser', 
  required: false,
)

pkg_libraries_private = [
]

if uriparser.found()

  required_libs += uriparser

else

  # Configure the CMake project with explicit build options
  uriparser_opts = cmake.subproject_options()
  uriparser_opts.add_cmake_defines({
    'URIPARSER_BUILD_TESTS': 'OFF',
    'URIPARSER_BUILD_DOCS': 'OFF',
    'URIPARSER_SHARED_LIBS': 'OFF',
    'URIPARSER_BUILD_TOOLS': 'OFF',
    'CMAKE_POSITION_INDEPENDENT_CODE': 'ON',
  })

  # Initialize subproject and pull the target
  uriparser_sub = cmake.subproject(
    'uriparser', 
    options: uriparser_opts
  )
  
  uriparser = uriparser_sub.dependency('uriparser')

  extra_libs += [ uriparser ]

endif

#
# Compiler flags
#
time_epoch = run_command('sh', '-c', 'echo "$SOURCE_DATE_EPOCH"', check : true).stdout().strip()
if time_epoch == ''
  time_epoch = run_command('date','+%Y%m%d', check: true).stdout().strip()
endif
app_conf.set('PACKAGE_CORE_BUILD', time_epoch)

#    cpp_args: [ , '-fno-lto' ],
add_project_arguments(cxx.get_supported_arguments([
  '-ggdb3',
  '-fvisibility=hidden',
  '-fPIC',
  '-DHAVE_CONFIG_H=1',
  '-Wno-overloaded-virtual',
  '-DBUILD_DATE='+time_epoch,
  get_option('buildtype').contains('debug') ? '-DDEBUG=1' : '-DNDEBUG=1',
]), language: 'cpp')

#
# Configuration
#
if library_type == 'static'
  app_conf.set('LIBUDJAT_STATIC', 1)
else
  app_conf.set('LIBUDJAT_DYNAMIC', 1)
endif



if dbus.found()
  app_conf.set('HAVE_DBUS', 1)
endif

if openssl.found()

  app_conf.set('HAVE_OPENSSL', 1)

  if cxx.compiles('#include <openssl/engine.h>', name : 'openssl-engine.h')

    app_conf.set('HAVE_OPENSSL_ENGINE', 1)
    lib_src += [
      'src/library/tools/crypto/backend/engine.cc',
    ]

    if cxx.has_header('ibmtss/tss.h')
      app_conf.set('HAVE_IBMTSS', 1)

      extra_libs += [
        cxx.find_library(
          'ibmtss',
          required: true,
        )
      ]

      pkg_libraries_private += [ '-libmtss']

    #
    # tpm2-tss-engine.h provided by tpm2-tss-engine-devel
    # requires tss2/tss2_tpm2_types.h provided by tpm2-0-tss-devel
    #
    elif cxx.compiles('#include <tpm2-tss-engine.h>', name : 'tpm2-tss-engine.h')

      app_conf.set('HAVE_TPM2_TSS_ENGINE_H', 1)

      # ENGINE-DIR = pkg-config --variable=enginesdir libcrypto

      extra_libs += [
        cxx.find_library(
          'tpm2tss',
          required: true,
          dirs: [
            dependency(
              'libcrypto', 
              method : 'pkg-config',
              required: true,
            ).get_variable('enginesdir'),
          ]
        )
      ]

      pkg_libraries_private += [ '-ltpm2tss']

    endif

    if cxx.compiles('#include <openssl/provider.h>', name : 'openssl-provider.h')
      app_conf.set('HAVE_OPENSSL_PROVIDER', 1)
      lib_src += [
        'src/library/tools/crypto/backend/provider.cc',
      ]
    endif
  
  endif

  install_headers(
    'src/include/udjat/tools/crypto.h',
    subdir: 'udjat/tools'  
  )

endif

if uriparser.found()
  app_conf.set('HAVE_URIPARSER', 1)
  uri_version = uriparser.version().split('.')
  uri_major_version = uri_version[0].to_int()
  uri_minor_version = uri_version[1].to_int()
  uri_micro_version = uri_version[2].to_int()
  app_conf.set('URI_VERSION_MAJOR', uri_major_version)
  app_conf.set('URI_VERSION_MINOR', uri_minor_version)
  app_conf.set('URI_VERSION_MICRO', uri_micro_version)
endif

if host_machine.system() != 'windows'

  app_conf.set('LIBDIR', 
    '@0@/@1@'.format(
      get_option('prefix'),
      get_option('libdir')
    )
  )

  app_conf.set('DATADIR', 
    '@0@/@1@'.format(
      get_option('prefix'),
      get_option('datadir')
    )
  )

  app_conf.set('LOCALEDIR', 
    '@0@/@1@'.format(
      get_option('prefix'),
      get_option('localedir')
    )
  )

endif

app_conf.set('HAVE_STRPTIME', cxx.has_function('strptime'))
app_conf.set('HAVE_STRCASESTR', cxx.has_function('strcasestr'))
app_conf.set('HAVE_LOCALTIME_R', cxx.has_function('localtime_r'))

if cxx.has_function('syslog', prefix: '#include <syslog.h>')
  app_conf.set('HAVE_SYSLOG', 1)
endif

if intl.found()
  app_conf.set('HAVE_LIBINTL', 1)
endif 

app_conf.set('PRODUCT_TITLE', product_title)
app_conf.set('PRODUCT_NAME',product_name)
app_conf.set('PRODUCT_DOMAIN',product_domain)

includes_dir = include_directories('src/include')

if host_machine.system() != 'windows'
  #
  # Check available engines for configuration
  #
  econf = dependency(
    'libeconf', 
    method : 'pkg-config',
    required: false,
    default_options: ['default_library=static']    
  )

  if econf.found() 

    app_conf.set('HAVE_ECONF', 1)

    private_libs += econf
    if cxx.has_header_symbol('libeconf.h','econf_readConfigWithCallback')
      app_conf.set('ECONF_HAVE_READ_CONFIG_WITH_CALLBACK', 1)
    endif

  else 

    econf_sub = dependency(
        'libeconf',
        required: false,
        fallback: [ 'libeconf', 'libeconf_dep' ],
        default_options: ['default_library=static']    
    ) 

    if econf_sub.found() 

      app_conf.set('ECONF_HAVE_READ_CONFIG_WITH_CALLBACK', 1)
      extra_libs += [ econf_sub ]
      app_conf.set('HAVE_ECONF', 1)

    else

      # Fallback to INIPARSER if libeconf is not found
      econf = dependency(
        'iniparser', 
        required: false, 
        method : 'pkg-config'
      )
      
      if econf.found()
        app_conf.set('HAVE_INIPARSER', 1)
      endif

      private_libs += [ econf ]

    endif

  endif

endif

#
# SystemD  (optional)
#
systemd = dependency(
  'libsystemd', 
  required: false,
  static: false,
)

if systemd.found()
  app_conf.set('HAVE_SYSTEMD', 1)
  required_libs += systemd
endif 

#
# Sources
#
lib_src += [
  'src/library/tools/object/abstract.cc',
  'src/library/tools/object/named.cc',
  'src/library/tools/object/object.cc',
  'src/library/tools/object/load.cc',
  'src/library/agent/agent.cc',
  'src/library/agent/factory.cc',
  'src/library/agent/event.cc',
  'src/library/agent/child.cc',
  'src/library/agent/push_back.cc',
  'src/library/agent/controller.cc',
  'src/library/agent/get.cc',
  'src/library/agent/path.cc',
  'src/library/agent/properties.cc',
  'src/library/agent/set.cc',
  'src/library/agent/setup/properties.cc',
  'src/library/agent/start.cc',
  'src/library/agent/state.cc',
  'src/library/agent/update.cc',
  'src/library/agent/root.cc',
  'src/library/agent/parse.cc',
  'src/library/alert/construct.cc',
  'src/library/alert/factory.cc',
  'src/library/alert/file.cc',
  'src/library/module/controller.cc',
  'src/library/module/module.cc',
  'src/library/module/unload.cc',
  'src/library/module/load.cc',
  'src/library/response.cc',
  'src/library/tools/http/status.cc',
  'src/library/tools/http/schema.cc',
  'src/library/request.cc',
  'src/library/state/level.cc',
  'src/library/state/parse.cc',
  'src/library/state/state.cc',
  'src/library/tools/activatable.cc',
  'src/library/tools/argparser.cc',
  'src/library/tools/application/application.cc',
  'src/library/tools/commandlineparser.cc',
  'src/library/tools/application/run.cc',
  'src/library/tools/application/setup.cc',
  'src/library/tools/application/loader.cc',
  'src/library/tools/application/argparser.cc',
  'src/library/tools/arguments.cc',
  'src/library/tools/base64.cc',
  'src/library/tools/cache.cc',
  'src/library/tools/config.cc',
  'src/library/tools/configuration.cc',
  'src/library/tools/converters.cc',
  'src/library/tools/event.cc',
  'src/library/tools/eventcontroller.cc',
  'src/library/tools/expand.cc',
  'src/library/tools/file/file.cc',
  'src/library/tools/file/watcher.cc',
  'src/library/tools/file/path.cc',
  'src/library/tools/file/handler.cc',
  'src/library/tools/http/error.cc',
  'src/library/tools/http/exception.cc',
  'src/library/tools/http/timestamp.cc',
  'src/library/tools/http/mimetype.cc',
  'src/library/tools/ip.cc',
  'src/library/tools/mainloop/service.cc',
  'src/library/tools/mainloop/handler.cc',
  'src/library/tools/mainloop/mainloop.cc',
  'src/library/tools/mainloop/os/' + host_machine.system() + '/timer.cc',
  'src/library/tools/message.cc',
  'src/library/tools/nic.cc',
  'src/library/tools/quark.cc',
  'src/library/tools/script.cc',
  'src/library/tools/schema.cc',
  'src/library/tools/authentication.cc',
  'src/library/tools/shortcut.cc',
  'src/library/tools/string/properties.cc',
  'src/library/tools/string/expand.cc',
  'src/library/tools/string/string.cc',
  'src/library/tools/subprocess.cc',
  'src/library/tools/systemservice/systemservice.cc',
  'src/library/tools/systemservice/args_' + host_machine.system() + '.cc',
  'src/library/tools/systemservice/tools_' + host_machine.system() + '.cc',
  'src/library/tools/timestamp.cc',
  'src/library/tools/properties.cc',
  'src/library/tools/url/methodfactory.cc',
  'src/library/tools/url/handler.cc',
  'src/library/tools/url/header.cc',
  'src/library/tools/url/unescape.cc',
  'src/library/tools/url/url.cc',
  'src/library/tools/variant/construct.cc',
  'src/library/tools/variant/set.cc',
  'src/library/tools/variant/get.cc',
  'src/library/tools/variant/type.cc',
  'src/library/tools/variant/csv.cc',
  'src/library/tools/variant/html.cc',
  'src/library/tools/variant/json.cc',
  'src/library/tools/variant/sh.cc',
  'src/library/tools/variant/xml.cc',
  'src/library/tools/variant/yaml.cc',
  'src/library/tools/variant/text.cc',
  'src/library/tools/variant/table.cc',
  'src/library/tools/exception.cc',
  'src/library/tools/logger/commandline.cc',
  'src/library/tools/logger/controller.cc',
  'src/library/tools/logger/file.cc',
  'src/library/tools/logger/level.cc',
  'src/library/tools/logger/misc.cc',
  'src/library/tools/logger/string.cc',
  'src/library/tools/logger/message.cc',
  'src/library/tools/logger/console.cc',
  'src/library/tools/logger/stream.cc',
  'src/library/tools/logger/argparser.cc',
  'src/library/tools/datatable/object.cc',
  'src/library/tools/interface.cc',
  'src/library/tools/action/abstract.cc',
  'src/library/tools/action/controller.cc',
  'src/library/tools/action/factory.cc',
  'src/library/tools/template.cc',
  'src/library/tools/testsuite.cc',
  'src/library/ui/console.cc',
  'src/library/ui/console/progress.cc',
  'src/library/ui/console/messages.cc',
  'src/library/ui/console/screen.cc',
  'src/library/ui/console/screen_' + host_machine.system() + '.cc',
  'src/library/ui/console/animation.cc',
  'src/library/module/os/' + host_machine.system() + '/close.cc',
  'src/library/module/os/' + host_machine.system() + '/load.cc',
  'src/library/module/os/' + host_machine.system() + '/locate.cc',
  'src/library/module/os/' + host_machine.system() + '/tools.cc',
  'src/library/tools/os/' + host_machine.system() + '/urlconnect.cc',
  'src/library/tools/os/' + host_machine.system() + '/socket.cc',
  'src/library/tools/url/handlers/file.cc',
  'src/library/tools/url/handlers/script.cc',
  'src/library/tools/url/handlers/smbios.cc',
  'src/library/ui/progress.cc',
  'src/library/ui/status.cc',
  'src/library/ui/menu.cc',
  'src/library/testcases.cc',
]

if openssl.found()
  lib_src += [
    'src/library/tools/crypto/key.cc',
    'src/library/tools/crypto/backend.cc',
    'src/library/tools/crypto/backend/legacy.cc',
    'src/library/tools/crypto/exception.cc',
  ]
endif

#
# SDK
# https://mesonbuild.com/Pkgconfig-module.html
#
pkg = import('pkgconfig')
pkg_extra_cflags = []

if openssl.found()
  pkg_extra_cflags += ['-DHAVE_UDJAT_CRYPTO=1']
endif

pkg_variables = [

  'version_major=@0@'.format(pkg_major_version),
  'version_minor=@0@'.format(pkg_minor_version),
  'version_micro=@0@'.format(pkg_micro_version),

  'product_name=@0@'.format(product_name),
  'product_domain=@0@'.format(product_domain),
  'product_title=@0@'.format(product_title),
  'build_id=@0@'.format(time_epoch),

  'package_name=lib@0@@1@_@2@'.format(product_name,pkg_major_version,pkg_minor_version),

  'module_path=${libdir}/@0@/@1@.@2@/modules/'.format(
    product_name,pkg_major_version,pkg_minor_version,
  ),
  'module_version=@0@_@1@'.format(pkg_major_version,pkg_minor_version),

]

if host_machine.system() == 'windows'

  # Supplied by win_iconv-devel-static
  app_conf.set('HAVE_ICONV',1)

  app_conf.set_quoted('LIBEXT', '.dll')

  install_headers(
    'src/include/udjat/win32/charset.h',
    'src/include/udjat/win32/cleanup.h',
    'src/include/udjat/win32/com.h',
    'src/include/udjat/win32/container.h',
    'src/include/udjat/win32/exception.h',
    'src/include/udjat/win32/handler.h',
    'src/include/udjat/win32/ip.h',
    'src/include/udjat/win32/path.h',
    'src/include/udjat/win32/registry.h',
    'src/include/udjat/win32/security.h',
    'src/include/udjat/win32/service.h',
    subdir: 'udjat/win32'  
  )

  lib_src += [
    'src/library/os/windows/icon.cc',
    'src/library/tools/mainloop/os/windows/eventworker.cc',
    'src/library/tools/mainloop/os/windows/handler.cc',
    'src/library/tools/mainloop/os/windows/handlercontroller.cc',
    'src/library/tools/mainloop/os/windows/service.cc',
    'src/library/tools/mainloop/os/windows/instance.cc',
    'src/library/tools/mainloop/os/windows/mainloop.cc',
    'src/library/tools/mainloop/os/windows/run.cc',
    'src/library/tools/mainloop/os/windows/hwndproc.cc',
    'src/library/tools/os/windows/adapter.cc',
    'src/library/tools/os/windows/application/application.cc',
    'src/library/tools/os/windows/application/description.cc',
    'src/library/tools/os/windows/application/path.cc',
    'src/library/tools/os/windows/application/utils.cc',
    'src/library/tools/os/windows/application/init.cc',
    'src/library/tools/os/windows/application/logdir.cc',
    'src/library/tools/os/windows/arguments.cc',
    'src/library/tools/os/windows/charset.cc',
    'src/library/tools/os/windows/com.cc',
    'src/library/tools/os/windows/event.cc',
    'src/library/tools/os/windows/eventcontroller.cc',
    'src/library/tools/os/windows/exception.cc',
    'src/library/tools/os/windows/file.cc',
    'src/library/tools/os/windows/file/copy.cc',
    'src/library/tools/os/windows/file/list.cc',
    'src/library/tools/os/windows/file/temporary.cc',
    'src/library/tools/os/windows/file/text.cc',
    'src/library/tools/os/windows/file/watcher.cc',
    'src/library/tools/os/windows/file/path.cc',
    'src/library/tools/os/windows/hostname.cc',
    'src/library/tools/os/windows/nic.cc',
    'src/library/tools/os/windows/registry.cc',
    'src/library/tools/os/windows/securityidentifier.cc',
    'src/library/tools/os/windows/service/handler.cc',
    'src/library/tools/os/windows/service/manager.cc',
    'src/library/tools/os/windows/service/security.cc',
    'src/library/tools/os/windows/shortcut.cc',
    'src/library/tools/os/windows/strptime.cc',
    'src/library/tools/os/windows/subprocess/handler.cc',
    'src/library/tools/os/windows/subprocess/init.cc',
    'src/library/tools/os/windows/subprocess/run.cc',
    'src/library/tools/os/windows/subprocess/start.cc',
    'src/library/tools/os/windows/subprocess/subprocess.cc',
    'src/library/tools/os/windows/subprocess/watcher.cc',
    'src/library/tools/os/windows/threadpool.cc',
    'src/library/tools/os/windows/utils.cc',
    'src/library/tools/os/windows/win32service.cc',
    'src/library/tools/os/windows/ip.cc',
    'src/library/tools/os/windows/logger.cc',
    'src/library/tools/os/windows/system.cc',
  ]

  if openssl.found()
    lib_src += [
      'src/library/tools/os/windows/tpm.cc',
    ]
  endif

  winlibs = [
      '-lintl', 
      '-lshlwapi', 
      '-lws2_32',
      '-lwtsapi32', 
      '-lole32', 
      '-loleaut32', 
      '-luuid', 
      '-liphlpapi', 
      '-lversion', 
      '-lnetshell', 
      '-lpathcch',
  ]

  pkg.generate(
    name: 'lib' + meson.project_name(),
    description: project_description,
    variables: pkg_variables,
    requires: required_libs,
    libraries: [ '-l' + meson.project_name() + '.dll' ],
    requires_private: private_libs,
    extra_cflags: pkg_extra_cflags,
    libraries_private: pkg_libraries_private,
  )

elif host_machine.system() == 'darwin'

  pkg.generate(
    name: 'lib' + meson.project_name(),
    description: project_description,
    variables: pkg_variables,
    requires: required_libs,
    libraries: [ '-l' + meson.project_name() ],
    requires_private: private_libs,
    extra_cflags: pkg_extra_cflags,
    libraries_private: pkg_libraries_private,
  )

  app_conf.set_quoted('LIBEXT', '.dlsym')

else

  lib_src += [
    'src/library/os/linux/icon.cc',
    'src/library/tools/mainloop/os/linux/service.cc',
    'src/library/tools/mainloop/os/linux/handler.cc',
    'src/library/tools/mainloop/os/linux/instance.cc',
    'src/library/tools/mainloop/os/linux/mainloop.cc',
    'src/library/tools/mainloop/os/linux/run.cc',
    'src/library/tools/mainloop/os/linux/glib.cc',
    'src/library/tools/os/linux/application/cache.cc',
    'src/library/tools/os/linux/application/init.cc',
    'src/library/tools/os/linux/application/application.cc',
    'src/library/tools/os/linux/arguments.cc',
    'src/library/tools/os/linux/event.cc',
    'src/library/tools/os/linux/eventcontroller.cc',
    'src/library/tools/os/linux/file.cc',
    'src/library/tools/os/linux/file/copy.cc',
    'src/library/tools/os/linux/file/list.cc',
    'src/library/tools/os/linux/file/move.cc',
    'src/library/tools/os/linux/file/sysconfig.cc',
    'src/library/tools/os/linux/file/sysconfig_value.cc',
    'src/library/tools/os/linux/file/temporary.cc',
    'src/library/tools/os/linux/file/text.cc',
    'src/library/tools/os/linux/file/path.cc',
    'src/library/tools/os/linux/file/watcher.cc',
    'src/library/tools/os/linux/hostname.cc',
    'src/library/tools/os/linux/ip.cc',
    'src/library/tools/os/linux/nic.cc',
    'src/library/tools/os/linux/shortcut.cc',
    'src/library/tools/os/linux/subprocess/controller.cc',
    'src/library/tools/os/linux/subprocess/handler.cc',
    'src/library/tools/os/linux/subprocess/init.cc',
    'src/library/tools/os/linux/subprocess/run.cc',
    'src/library/tools/os/linux/subprocess/start.cc',
    'src/library/tools/os/linux/subprocess/subprocess.cc',
    'src/library/tools/os/linux/threadpool.cc',
    'src/library/tools/os/linux/econf.cc',
    'src/library/tools/os/linux/iniparser.cc',
    'src/library/tools/os/linux/system.cc',
    'src/library/tools/os/linux/netlink_routes.cc',
  ]

  if openssl.found()
    lib_src += [
      'src/library/tools/os/linux/tpm.cc',
    ]
  endif

  pkg.generate(
    name: 'lib' + meson.project_name(),
    description: project_description,
    variables: pkg_variables,
    requires: required_libs,
    libraries: [ '-l' + meson.project_name() ],
    requires_private: private_libs,
    extra_cflags: pkg_extra_cflags,
    libraries_private: pkg_libraries_private,
 )

  pkg.generate(
    name: 'lib' + meson.project_name() + '-static',
    description: project_description,
    variables: pkg_variables,
    extra_cflags: pkg_extra_cflags + [
      '-DLIBUDJAT_STATIC',
      '-pthread',
    ],
    requires: private_libs + required_libs,
    libraries: [ '-l:lib' + meson.project_name() + '.a', '-ldl', '-pthread' ] + pkg_libraries_private,
  )

  if cxx.compiles('#include <unistd.h>', name : 'unistd.h')
    app_conf.set('HAVE_UNISTD_H', 1)
  endif

  if cxx.compiles('#include <filesystem>', name : 'filesystem')
    app_conf.set('HAVE_FILESYSTEM_H', 1)
  endif

  app_conf.set_quoted('LIBEXT', '.so')

  install_headers(
    'src/include/udjat/linux/network.h',
    subdir: 'udjat/linux'  
  )


endif

#
# Targets
#
config_h = [
  configure_file(
      output : 'config.h', 
      configuration : app_conf
  )
]

#
# Documentation
#
if get_option('enable_docs') and not meson.is_subproject()

  doxygen = find_program('doxygen', required: false)
  if doxygen.found()

    doxy_conf = configuration_data()
    doxy_conf.set('PACKAGE_NAME', meson.project_name())
    doxy_conf.set('PACKAGE_VERSION', meson.project_version())
    doxy_conf.set(
      'HAVE_DOT',
      find_program('dot', required: false).found() ? 'YES' : 'NO'
    )
    doxy_conf.set('DOXYGEN_OUTPUT', meson.current_build_dir())
    doxy_conf.set('DOXYGEN_INPUT', meson.project_source_root() / 'src')
    doxy_conf.set('DOXYGEN_README', meson.project_source_root() / 'README.md')
    doxy_conf.set(
      'DOXYGEN_STRIP_FROM_PATH',
      meson.project_source_root() / 'src'
    )

    doxyfile = configure_file(
      input: 'doc/Doxyfile.in',
      output: 'Doxyfile',
      configuration: doxy_conf
    )

    custom_target(
      'doc',
      input: doxyfile,
      output: 'html',
      command: [doxygen, '@INPUT@'],
      depend_files: meson.project_source_root() / 'README.md',
      install: true,
      install_dir: get_option('datadir') / 'doc' / ('lib' + meson.project_name()),
      install_tag: 'doc',
      build_by_default: true,
      console: true
    )

  else
    warning('doxygen not found, documentation will not be built')
  endif

endif

if host_machine.system() == 'windows'

  configure_file(
    input : 'src/library/os/windows/app-manifest.xml.in',
    output : 'app-manifest.xml',
    configuration : app_conf
  )

  # https://mesonbuild.com/Windows-module.html
  windows = import('windows')
  resources = windows.compile_resources(
    configure_file(
      input : 'src/library/os/windows/resources.rc.in',
      output : 'resources.rc',
      configuration : app_conf
    )
  )

  libudjat = library(
    meson.project_name(), 
    config_h + lib_src + resources,
    install: true,
    gnu_symbol_visibility: 'hidden',
    dependencies: required_libs + private_libs + extra_libs,
    include_directories: includes_dir,
    link_args: winlibs,
  )

elif host_machine.system() == 'darwin'

  libudjat = library(
    meson.project_name(), 
    config_h + lib_src,
    install: true,
    version : libversion,
    soversion : libversion,
    gnu_symbol_visibility: 'hidden',
    dependencies: required_libs + private_libs + extra_libs + [ cxx.find_library('dl')],
    include_directories: includes_dir,
  )

else

  libudjat = library(
    meson.project_name(), 
    config_h + lib_src,
    install: true,
    version : libversion,
    soversion : libversion,
    cpp_args: [ '-ffat-lto-objects' ],
    gnu_symbol_visibility: 'hidden',
    dependencies: required_libs + private_libs + extra_libs + [ cxx.find_library('dl')],
    include_directories: includes_dir,
  )

endif

libudjat_dep = declare_dependency(
  link_with : libudjat,
  include_directories : includes_dir,
  variables: pkg_variables,
) 

executable(
  meson.project_name(),
  config_h + [ 'src/testprogram/main.cc' ],
  cpp_args: [ '-DTEST_PROGRAM' ],
  install: false,
  link_with : [ libudjat ],
  dependencies: required_libs + private_libs + extra_libs,
  include_directories: includes_dir
)

executable(
  meson.project_name() + '-loader',
  config_h + [ 'src/testprogram/main.cc' ],
  cpp_args: [ '-DSDK_APP' ],
  install: true,
  link_with : [ libudjat ],
  dependencies: required_libs + private_libs + extra_libs,
  include_directories: includes_dir
)

#
# RPM Macros
#  
rpm = find_program('rpm', required: false)
if rpm.found()
 
  macros_conf = configuration_data()
  macros_conf.set('PRODUCT_NAME',product_name)
  macros_conf.set('PRODUCT_VERSION', meson.project_version())
  macros_conf.set('PRODUCT_VERSION_MAJOR', pkg_major_version)
  macros_conf.set('PRODUCT_VERSION_MINOR', pkg_minor_version)
  macros_conf.set('PRODUCT_VERSION_MICRO', pkg_micro_version)

  macros_conf.set('PREFIX',get_option('prefix'))
  macros_conf.set('LIBDIR',get_option('libdir'))

  configure_file(
    input : 'rpm/macros.in',
    output : 'macros.@0@'.format(product_name),
    install: true,
    install_dir: run_command(rpm, '--eval', '%{_rpmmacrodir}', check: true).stdout().strip(), 
    configuration : macros_conf
  )

endif

install_headers(
  'src/include/udjat.h',
  'src/include/udjat/agent.h',
  'src/include/udjat/action.h',
  'src/include/udjat/alert.h',
  'src/include/udjat/defs.h',
  'src/include/udjat/module.h',
  'src/include/udjat/authentication.h',
  subdir: 'udjat'  
)

install_headers(
  'src/include/udjat/agent/level.h',
  'src/include/udjat/agent/state.h',
  'src/include/udjat/agent/percentage.h',
  subdir: 'udjat/agent'  
)

install_headers(
  'src/include/udjat/alert/file.h',
  'src/include/udjat/alert/url.h',
  subdir: 'udjat/alert'  
)

install_headers(
  'src/include/udjat/module/abstract.h',
  subdir: 'udjat/module'  
)

install_headers(
  'src/include/udjat/net/interface.h',
  subdir: 'udjat/net'  
)

install_headers(
  'src/include/udjat/net/ip/address.h',
  subdir: 'udjat/net/ip'  
)

install_headers(
  'src/include/udjat/tools/url/handler.h',
  subdir: 'udjat/tools/url'  
)

install_headers(
  'src/include/udjat/tools/activatable.h',
  'src/include/udjat/tools/base64.h',
  'src/include/udjat/tools/cleanup.h',
  'src/include/udjat/tools/configuration.h',
  'src/include/udjat/tools/container.h',
  'src/include/udjat/tools/converters.h',
  'src/include/udjat/tools/event.h',
  'src/include/udjat/tools/expander.h',
  'src/include/udjat/tools/intl.h',
  'src/include/udjat/tools/message.h',
  'src/include/udjat/tools/interface.h',
  'src/include/udjat/tools/network.h',
  'src/include/udjat/tools/object.h',
  'src/include/udjat/tools/quark.h',
  'src/include/udjat/tools/response.h',
  'src/include/udjat/tools/schema.h',
  'src/include/udjat/tools/script.h',
  'src/include/udjat/tools/service.h',
  'src/include/udjat/tools/singleton.h',
  'src/include/udjat/tools/subprocess.h',
  'src/include/udjat/tools/systemservice.h',
  'src/include/udjat/tools/threadpool.h',
  'src/include/udjat/tools/timestamp.h',
  'src/include/udjat/tools/value.h',
  'src/include/udjat/tools/variant.h',
  'src/include/udjat/tools/application.h',
  'src/include/udjat/tools/commandlineparser.h',
  'src/include/udjat/tools/argumentparser.h',
  'src/include/udjat/tools/exception.h',
  'src/include/udjat/tools/file.h',
  'src/include/udjat/tools/handler.h',
  'src/include/udjat/tools/logger.h',
  'src/include/udjat/tools/mainloop.h',
  'src/include/udjat/tools/request.h',
  'src/include/udjat/tools/string.h',
  'src/include/udjat/tools/timer.h',
  'src/include/udjat/tools/url.h',
  'src/include/udjat/tools/system.h',
  'src/include/udjat/tools/interface.h',
  'src/include/udjat/tools/datatable.h',
  'src/include/udjat/tools/percentage.h',
  'src/include/udjat/tools/socket.h',
  'src/include/udjat/tools/memory.h',
  'src/include/udjat/tools/properties.h',
  'src/include/udjat/tools/loader.h',
  'src/include/udjat/tools/testsuite.h',
  subdir: 'udjat/tools'  
)

install_headers(
  'src/include/udjat/tools/file/temporary.h',
  'src/include/udjat/tools/file/watcher.h',
  'src/include/udjat/tools/file/handler.h',
  'src/include/udjat/tools/file/path.h',
  'src/include/udjat/tools/file/text.h',
  'src/include/udjat/tools/file/list.h',
  subdir: 'udjat/tools/file'  
)

install_headers(
  'src/include/udjat/tools/http/error.h',
  'src/include/udjat/tools/http/status.h',
  'src/include/udjat/tools/http/statuscodes.h',
  'src/include/udjat/tools/http/exception.h',
  'src/include/udjat/tools/http/method.h',
  'src/include/udjat/tools/http/timestamp.h',
  'src/include/udjat/tools/http/mimetype.h',
  subdir: 'udjat/tools/http'  
)

install_headers(
  'src/include/udjat/ui/icon.h',
  'src/include/udjat/ui/console.h',
  'src/include/udjat/ui/progress.h',
  'src/include/udjat/ui/status.h',
  'src/include/udjat/ui/menu.h',
  'src/include/udjat/ui/animation.h',
  subdir: 'udjat/ui'  
)

install_headers(
  'src/include/udjat/tools/actions/abstract.h',
  subdir: 'udjat/tools/actions'  
)

install_headers(
  'src/include/udjat/ui/console/menu.h',
  'src/include/udjat/ui/console/progress.h',
  subdir: 'udjat/ui/console'
)


