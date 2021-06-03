# QNX Hypervisor
A hypervisor creates and hosts virtual machines (VM).

The main purpose is to provide software isolation and to manage hardware access.

Set up is very dependent on hardware. The less hardware-supported virtualization the more software solutions are needed.

## Two types of hypervisors
### Type 1 (or "bare metal")
Acts like a lightweight operating system and runs directly on the host's hardware. Hypervisor is as close to metal as possible, integrated with the operating system.

QNX hypervisor is type 1, provides an architecture that scales up to Type 2 environments.

### Type 2 (or "hosted")
Runs as a software layer on an operating system.
Hypervisor runs in user space on top of an operating system.

VMWare and VirtualBox are two common ones






