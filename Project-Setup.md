# Requirements
- `Xen` >= `4.6`
- `pkgconfig`
- `Windows 7` VM in `Libvirt`
- [`LibVMI`](https://github.com/libvmi/libvmi)
- [`radare2`](https://github.com/radare/radare2) >= `2.9.0`

# Installation
## Xen hypervisor

`r2vmi` has been tested on Ubuntu `Bionic Beaver 18.04.1 LTS`, which provides `Xen 4.9`

~~~
$ sudo apt-get install xen-system-amd64
~~~

You can install `pkgconfig` too:

~~~
$ sudo apt-get install pkg-config
~~~

## Windows 7 VM

`r2vmi` has been tested on `Windows 7` installed from this [Packer template](https://github.com/KVM-VMI/nitro/blob/master/tests/vm_templates/windows_7_x64.json)
You can reuse the same ISO, and use your own flavor of Windows 7.

Make sure to import the image in `Libvirt`.

## LibVMI

1. Compile and install `LibVMI`, explicitely enabling the support for Xen (to be sure)
~~~
$ cd libvmi
$ ./configure --enable-xen
$ make -j4
$ sudo make install
$ sudo ldconfig
~~~

2. Go to [`libvmi/tools/windows-offset-finder`](https://github.com/libvmi/libvmi/tree/master/tools/windows-offset-finder) and install the required dependencies to use the [`rekall_offset_finder`](https://github.com/libvmi/libvmi/blob/master/tools/windows-offset-finder/rekall_offset_finder.py) script.
3. Start the `Windows 7` VM in `Libvirt`. Wait for the desktop.
4. Run the `rekall-offset-finder` script:
~~~
$ sudo venv/bin/python rekall_offset_finder.py <vm_name>
~~~
5. A `LibVMI` config entry has been generated. Insert it into a config file, which will be searched at the following locations:
    - `/etc/libvmi.conf`
    - `$HOME/etc/libvmi.conf`
    - `$PWD/libvmi.conf`
6. Check the `LibVMI` configuration with the `exmaples/vmi-process-list` test:
~~~
$ ./examples/vmi-process-list <vm_name>
...
~~~

## Radare2

Installation guide is available on the project's [`README`](https://github.com/radare/radare2)

## r2vmi plugins

To install the plugins, simply run:
~~~
$ make
$ make install
~~~

They will be copied to the output of `r2 -HR2_USER_PLUGINS` (`$HOME/.config/radare2/plugins`)

Checking:
~~~
$ r2 -L | grep vmi
rwd  vmi      VMI IO plugin for r2 vmi://[vm_name]:[pid] (LGPL)
~~~

**Congratulations**, you are ready to use r2vmi !

_Note 1: If `pkgconfig` cannot locate `r2` `.pc` modules, you need to set the following environment variables:_
~~~
export PKG_CONFIG_PATH=/usr/lib/pkgconfig
~~~

_Note 2: If the plugins don't appear, it might be due to a loading error.
To display them, use:_
~~~
R_DEBUG=yes r2 -L
~~~