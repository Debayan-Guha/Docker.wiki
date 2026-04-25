# What is container
A docker container is a light-weight, standalone, executable package of software that includes everything needed to run an application.

**A docker image is a blueprint (class), A container is like a house built from that blueprint (object). We can have many objects (container) built from that same blueprint image.**

---

# OCI (Open Container Initiative)
It is a open goverance structure for the express purpose of creating open industry standards around container formats and runtime.

**OCI is all about setting standards for how containers and container images should be formatted and run. It is a kind of like making sure all the shipping containers in the world can fit on any track or ship.**

## Specification
* ***Runtime Specification :*** It is a document that describes how to execute a container, including its resources and security settings.
* ***Image Specification :*** The image specification describes the structure of a container image like its layer and configuration.
* ***Distribution Specification :*** It outlines how container images are shared and store in registries.

---

# Evolution Of Virtualization

## Bare Metal

* ***Hellish dependency conflicts***
* ***Low utilization efficiency***
* ***Large blast radius :*** If one application crashes on a physical computer, it can mess up other applications running on the same machine.
* ***Slow startup and Slow shutdown :*** In minutes
* ***Very slow provisioning and decommissioning :*** Imagine you are setting a new computer. **Provisioning** is like gettng all the parts ready and putting them together. **Decommissioning** is the opposite taking everything apart when you are done. So it takes a long time.

```
┌──────────────────────────────────────────────────────────────┐
│            Host Machine (Physical Server)                    │
│                                                              │
│   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐     │
│   │ Application A│   │ Application B│   │ Application C│     │
│   └──────┬───────┘   └──────┬───────┘   └──────┬───────┘     │
│          │                  │                  │             │
│          └──────────┬───────┴────────┬─────────┘             │
│                     │                │                       │
│   ┌──────────────────────────────────────────────────────┐   │
│   │        Binaries / Libraries (Shared)                 │   │
│   └──────────────────────────┬───────────────────────────┘   │
│                              │                               │
│   ┌──────────────────────────────────────────────────────┐   │
│   │             Operating System (OS)                    │   │
│   └──────────────────────────┬───────────────────────────┘   │
│                              │                               │
│   ┌──────────────────────────────────────────────────────┐   │
│   │         Physical Hardware (CPU, RAM, Disk)           │   │
│   └──────────────────────────────────────────────────────┘   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## Virtual Machines

* ***No dependency conflicts***
* ***Better utilization efficiency***
* ***Small blast radius :*** If one application crashes on a physical computer, it does not mess up other applications running on the same machine.
* ***Faster startup and shutdown :*** In minutes
* ***Faster provisioning and decommissioning :*** Creating or deleting a VM is much quicker than setting up or tearing down a physical machine, as it is mostly software-driven.

**Types of Hypervisors**

* ***Type 1 Hypervisor (Bare Metal) :*** Runs directly on physical hardware (no host OS in between).

**Examples:**
- VMware ESXi  
- Microsoft Hyper-V  
- Xen  


* ***Type 2 Hypervisor (Hosted) :*** Runs on top of an existing operating system.

**Examples:**
- Oracle VirtualBox  
- VMware Workstation  
- Parallels Desktop  

```
┌──────────────────────────────────────────────────────────────┐
│            Host Machine (Physical Server)                    │
│                                                              │
│   ┌───────────────────────┐   ┌───────────────────────┐      │
│   │       VM 1            │   │        VM 2           │      │
│   │  ┌──────────────┐     │   │  ┌──────────────┐     │      │
│   │  │ Application A│     │   │  │ Application B│     │      │
│   │  ├──────────────┤     │   │  ├──────────────┤     │      │
│   │  │  Binaries /  │     │   │  │  Binaries /  │     │      │
│   │  │  Libraries   │     │   │  │  Libraries   │     │      │
│   │  ├──────────────┤     │   │  ├──────────────┤     │      │
│   │  │   Guest OS   │     │   │  │   Guest OS   │     │      │
│   │  └──────────────┘     │   │  └──────────────┘     │      │
│   └───────────────────────┘   └───────────────────────┘      │
│                                                              │
│   ┌──────────────────────────────────────────────────────┐   │
│   │                  Hypervisor (Type 1)                 │   │
│   └──────────────────────────┬───────────────────────────┘   │
│                              │                               │
│   ┌──────────────────────────────────────────────────────┐   │
│   │        Physical Hardware (CPU, RAM, Disk)            │   │
│   └──────────────────────────────────────────────────────┘   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## Containers

* ***No dependency conflicts (Process-level isolation) :*** Each container has its own libraries and dependencies, avoiding conflicts between applications.
* ***High utilization efficiency :*** Containers share the host OS kernel, so they are lightweight and use resources more efficiently than VMs.
* ***Very small blast radius :*** If one container crashes, it does not affect other containers running on the same host.
* ***Very fast startup and shutdown :*** In seconds (no full OS boot required).
* ***Very fast provisioning and decommissioning :*** Containers can be created and removed almost instantly since they are just processes.
* ***Light weight enough to use in development***

```
┌──────────────────────────────────────────────────────────────┐    ┌──────────────────────────────────────────────────────────────┐
│ Host Machine (Physical Server / Desktop)                     │    │ Host Machine (Physical Server)                               │
│                                                              │    │                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │    │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │ Container A  │  │ Container B  │  │ Container C  │        │    │  │ Container A  │  │ Container B  │  │ Container C  │        │
│  │ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────┐ │        │    │  │ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────┐ │        │
│  │ │ App A    │ │  │ │ App B    │ │  │ │ App C    │ │        │    │  │ │ App A    │ │  │ │ App B    │ │  │ │ App C    │ │        │
│  │ ├──────────┤ │  │ ├──────────┤ │  │ ├──────────┤ │        │    │  │ ├──────────┤ │  │ ├──────────┤ │  │ ├──────────┤ │        │
│  │ │ Libs/Bin │ │  │ │ Libs/Bin │ │  │ │ Libs/Bin │ │        │    │  │ │ Libs/Bin │ │  │ │ Libs/Bin │ │  │ │ Libs/Bin │ │        │
│  │ └──────────┘ │  │ └──────────┘ │  │ └──────────┘ │        │    │  │ └──────────┘ │  │ └──────────┘ │  │ └──────────┘ │        │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘        │    │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘        │
│         │                 │                 │                │    │         │                 │                 │                │
│         └──────────┬──────┴────────┬────────┘                │    │         └──────────┬──────┴────────┬────────┘                │
│                    │               │                         │    │                    │               │                         │
│  ┌──────────────────────────────────────────────────────┐    │    │  ┌──────────────────────────────────────────────────────┐    │
│  │ Container Runtime (containerd / CRI-O / Docker)      │    │    │  │ Container Runtime (Docker)                           │    │
│  └──────────────────────────┬───────────────────────────┘    │    │  └──────────────────────────┬───────────────────────────┘    │
│                             │                                │    │                             │                                │
│  ┌──────────────────────────────────────────────────────┐    │    │  ┌──────────────────────────────────────────────────────┐    │
│  │ Desktop Platform (Docker Desktop / Podman Desktop)   │    │    │  │ Operating System (OS Kernel)                         │    │
│  └──────────────────────────┬───────────────────────────┘    │    │  └──────────────────────────┬───────────────────────────┘    │
│                             │                                │    │                             │                                │
│  ┌──────────────────────────────────────────────────────┐    │    │  ┌──────────────────────────────────────────────────────┐    │
│  │ Operating System (OS Kernel)                         │    │    │  │ Physical Hardware (CPU, RAM, Disk)                   │    │
│  └──────────────────────────┬───────────────────────────┘    │    │  └──────────────────────────────────────────────────────┘    │
│                             │                                │    │                                                              │
│  ┌──────────────────────────────────────────────────────┐    │    │                                                              │
│  │ Physical Hardware (CPU, RAM, Disk)                   │    │    │                                                              │
│  └──────────────────────────────────────────────────────┘    │    │                                                              │
│                                                              │    │                                                              │
└──────────────────────────────────────────────────────────────┘    └──────────────────────────────────────────────────────────────┘
Container Runtime : Software responsible for running containers (e.g., containerd, CRI-O, Docker).
Desktop Container Platform : Tools that provide a local environment to build and run containers (e.g., Docker Desktop, Podman Desktop).
```
---

# Linux Building Blocks

## Namespaces
Namespaces are the features of linux kernel that partitions kernel resources. This means that one set processess sees one set of resources while another set of processes sees a different set of resources. It is like having multiple isolated workspaces on a single computer.

## C groups
Short for **Control Groups** , are a linux kernel feature tjat limits accounts for and isolates the resource usuage of a ciollection of processes. _Think of it like setting boundaries for how much of your computer's resources (like cpu, memory, etc) a group of program can use._

```
┌──────────────────────────────┐      ┌──────────────────────────────┐
│        Application A         │      │        Application B         │
│                              │      │                              │
│ • Use up to 30% CPU          │      │ • Use up to 40% CPU          │
│   (cpu.shares)               │      │   (cpu.shares)               │
│                              │      │                              │
│ • Use up to 50 MB Memory     │      │ • Use up to 100 MB Memory    │
│   (memory.limit_in_bytes)    │      │   (memory.limit_in_bytes)    │
│                              │      │                              │
│ • Throttle reads to          │      │ • Throttle reads to          │
│   5 MB/sec                   │      │   10 MB/sec                  │
└──────────────────────────────┘      └──────────────────────────────┘
```

---

# Union Mount File System (Overlayfs)
It is a way to combine multiple file systems into one. It is like stacking transparent layers on top of each other. You see all the files and folders as if they are in one place, even through they miught be stored in different locations.

Think of it like this : _You have a base layer with some files and you add a new layer with some changes. UnionFs let you seee all the files from both layers, but if there are any files with the same name, the ones in the top layer **hide** the ones in the bottom layer. It is a clever way to manage files and updates without having to copy everything around._

```
                 ┌──────────────────────────────────┐
                 │   Merged View (mount point)      │
                 │        (what you see)            │
                 │----------------------------------│
                 │ file1.txt                        │
                 │ file2.txt (modified)             │
                 │ file3.txt (new)                  │
                 └──────────────▲───────────────────┘
                                │
                 ┌──────────────┴──────────────┐
                 │     Upper Layer (upperdir)  │
                 │     (Writable Layer)        │
                 │-----------------------------│
                 │ file2.txt (modified)        │
                 │ file3.txt (new)             │
                 └──────────────▲──────────────┘
                                │
                 ┌──────────────┴──────────────┐
                 │     Lower Layer (lowerdir)  │
                 │     (Read-only Layer)       │
                 │-----------------------------│
                 │ file1.txt                   │
                 │ file2.txt (original)        │
                 └─────────────────────────────┘

             OverlayFS = lowerdir + upperdir → merged view
```

---

# Understanding Data with Containers

* ***Ephemeral Nature & Writable Layer :*** Containers store runtime changes in a writable layer on top of read-only image layers. This data is temporary and is lost when the container is removed.
* ***Image Layers (Read-only) :*** Container images are made of multiple read-only layers. Any changes during execution are not saved back to the image.
* ***Data Persistence :*** To retain data beyond the container lifecycle, external storage mechanisms are required.
* ***Volumes :*** Managed by Docker and stored outside the container. Preferred method for persistent and reliable data storage.
* ***Bind Mounts :*** Map directories from the host machine into the container, allowing direct access to host files.
* ***tmpfs Mounts :*** Store data in memory (RAM). Fast but temporary—data is lost when the container stops.
* ***Data Sharing :*** Multiple containers can use the same volume to share data and communicate.
* ***Separation of Concerns :*** Containers handle application logic, while external storage (volumes) manages data.
* ***Backup, Portability & Performance :*** Volumes can be backed up, migrated, and generally offer better performance than container writable layers.