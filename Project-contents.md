The project is divided into two main packages:

* `drakcore*.deb` - system core, provides a web interface, an internal task queue and object storage
* `drakrun*.deb` - sandbox worker, should be installed where you want to run your Virtual Machines (Intel CPU with VT-x and EPT is required)

Please note that the [DRAKVUF engine](https://github.com/tklengyel/drakvuf) is a separate project authored by Tamas K Lengyel.

### Sandbox Core

The system core package `drakcore*.deb` consists of the following services:

* `drak-web` - web interface that allows user to interact with the sandbox
* `drak-system` - internal task management system, using for dispatching jobs between workers
* `drak-minio` - builtin object storage on which analysis results are stored
* `drak-postprocess` - responsible for processing raw analysis logs into more usable form

### Sandbox Worker

A worker package `drakrun*.deb` is basically a wrapper around DRAKVUF project that spins off `drakrun` service instances. These instances are processing the queued suspicious files one after another, using appropriate infrastructure. This component also features a `draksetup` command that makes it easier to setup configuration that is necessary to run services.
