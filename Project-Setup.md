# Requirements
- `Xen >= 4.6`
- `Windows 7` VM in `Libvirt`
- [`LibVMI`](https://github.com/libvmi/libvmi)
- [`radare2`](https://github.com/radare/radare2)
- `pkg-config`

# Installation
## Xen hypervisor

`r2vmi` has been tested on Ubuntu `Bionic Beaver 18.04.1 LTS`, which provides `Xen 4.9`

~~~
$ sudo apt-get install xen-system-amd64
~~~

## Windows 7 VM

`r2vmi` has been tested on `Windows 7` installed from this [Packer template](https://github.com/KVM-VMI/nitro/blob/master/tests/vm_templates/windows_7_x64.json)

Import the image in `Libvirt`

## LibVMI

1. Compile and install `LibVMI` system-wide, enabling the support for Xen explicitely (to be sure)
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
6. Check the `LibVMI` configuration with the `exmaples/vmi-process-list` program:
~~~
$ ./examples/vmi-process-list <vm_name>
...
~~~