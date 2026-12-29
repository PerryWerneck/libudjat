# libudjat

The Eye of Horus — core library for the [Udjat](https://github.com/PerryWerneck/udjat) monitoring stack.

libudjat is a C++17 library for building agents, services, and loadable modules that watch system state, raise alerts, and expose that data over HTTP and other backends. It runs on Linux and Windows.

![Platform: Linux/Windows](https://img.shields.io/badge/Platform-Linux/Windows-blue.svg)
[![License: LGPL v3](https://img.shields.io/badge/License-LGPL%20v3-blue.svg)](https://www.gnu.org/licenses/lgpl-3.0)
[![CodeQL Advanced](https://github.com/PerryWerneck/libudjat/actions/workflows/codeql.yml/badge.svg)](https://github.com/PerryWerneck/libudjat/actions/workflows/codeql.yml)
[![build result](https://build.opensuse.org/projects/home:PerryWerneck:udjat/packages/libudjat/badge.svg?type=percent)](https://build.opensuse.org/package/show/home:PerryWerneck:udjat/libudjat)

## Features

- **Agent tree** — hierarchical Abstract::Agent objects with values, states, and update timers
- **Loadable modules** — Module plugins discovered at runtime from the product module path
- **Alerts and actions** — Alert and Activatable objects fired on agent events
- **Application host** — Application loads XML definitions, runs the main loop, and can install as a system service
- **URL and HTTP** — URL handling, MIME types, and request/response objects
- **Logging and console UI** — Logger plus progress, status, and menu helpers
- **OS abstraction** — files, subprocesses, network interfaces, timestamps, configuration, and crypto backends

Optional dependencies include pugixml, OpenSSL, libsystemd, SMBIOS (`dmiget`), and VM detection (`vmdetect`).

## Installation

Binary packages for supported Linux distributions are published on the
[Open Build Service](https://software.opensuse.org/download.html?project=home%3APerryWerneck%3Audjat&package=libudjat).

Development files come from the `libudjat-devel` package. Applications and modules link with:

```sh
pkg-config --cflags --libs libudjat
```

## Building from source

Requirements: a C++17 compiler, [Meson](https://mesonbuild.com/), Ninja, and pkg-config. Doxygen is used for API documentation.

```sh
meson setup .build
meson compile -C .build
meson install -C .build
```

Useful Meson options:

| Option | Default | Purpose |
| --- | --- | --- |
| `enable_pugixml` | `true` | XML configuration and agent definitions |
| `enable_vmdetect` | `true` | Virtual machine detection |
| `enable_dmiget` | `true` | SMBIOS / DMI data |
| `enable_docs` | `true` | Build and install Doxygen HTML |

Example:

```sh
meson setup .build -Denable_docs=true -Denable_dmiget=false
```

HTML API docs are generated during the default build when Doxygen is available, and install to `$prefix/share/doc/libudjat/html`.

## Using the library

A minimal host loads XML definitions and runs until stopped:

```cpp
#include <udjat/tools/application.h>
#include <udjat/tools/logger.h>

using namespace Udjat;

int main(int argc, char **argv) {
    Logger::console(true);
    Application app(argc, argv);
    return app.run("test.xml");
}
```

Agents, modules, and alerts are declared in XML:

```xml
<udjat>
    <module name="http" required="no" />

    <agent name="intvalue" type="integer" value="0">
        <state name="sample" value="0" summary="The intvalue is 0" level="ready" />
    </agent>
</udjat>
```

The `udjat-loader` tool in this tree is a small host for the same purpose during module development.

## Layout

| Path | Contents |
| --- | --- |
| `src/include/udjat/` | Public headers |
| `src/library/` | Library implementation |
| `src/testprogram/` | Test host (`udjat` / `udjat-loader`) |
| `doc/` | Doxygen config and OpenAPI sketch |
| `conf.d/` | Sample configuration |

Start with `udjat.h`, then `udjat/agent.h`, `udjat/module.h`, and `udjat/tools/application.h`.

## License

libudjat is licensed under the GNU Lesser General Public License v3.0 or later. See [LICENSE](LICENSE) for the full text.
