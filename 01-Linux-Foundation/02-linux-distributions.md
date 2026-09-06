# Chapter 2: Linux Distributions & Families

## What is a Linux Distribution?

A Linux distribution is also known as distro's. It is a collection of software making up a Linux based OS. A distribution consists of the Linux kernel, a number of other system tools for file-related operations, user management and software package management.

## The Linux Kernel Distribution Families

There are different families of Linux distributions based on their origin and package management system.

### Major Distribution Families

```
Linux Kernel (Core)
    ↓
Includes ─→ Distros Families: Debian, RHEL, SUSE, Other Distributions
            └─→ Individual Distributions
```

## The Debian Family

**Debian** is the upstream for Ubuntu and for several other distributions.

The Debian distribution is upstream for Ubuntu and for several other distributions. In turn, Ubuntu is upstream for Linux Mint and other distributions. It is commonly used on both servers and computers.

### Key Points About Debian

- Open-source project
- Owned by no corporation
- Has strong draw or stability
- Provides one of the largest and most complete software repository to fit user of any Linux distribution
- Ubuntu aims at providing a good compromise between long-term stability and ease of use
- Ubuntu got most of its packages from Debian's stable branch

### Debian-Based Distributions

- **Ubuntu** — Most popular Debian-based distro
- **Linux Mint** — Desktop-focused, based on Ubuntu

## The Red Hat Family

**Red Hat Enterprise Linux (RHEL)** heads the family that includes CentOS, CentOS Stream, Fedora, and Oracle Linux.

The basic version of CentOS is also virtually identical to RHEL. The most popular Linux distribution in enterprise environment.

However, CentOS 8 has no scheduled updates after 2021.

The supplement is CentOS 8 Stream.

The key difference b/w the 2 versions is the CentOS 8 Stream receives updates before RHEL, whereas CentOS receives them after RHEL.

### Red Hat Family Characteristics

- Uses RPM-based package manager (yum, dnf)
- Popular in enterprise environments
- CentOS 8 Stream is more stable and more tested than older versions
- Fedora is the testing ground for RHEL features

## The SUSE Family

The relationship between SUSE and openSUSE is done similar to the one discussed between RHEL, CentOS and Fedora.

The two products are extremely similar. The relationship is like Fedora and RHEL where SUSE is the stable version and openSUSE is bleeding edge.

### Key Points About SUSE Family

- SUSE Linux enterprise server (SLES) is upstream for openSUSE
- Two products are extremely similar
- SLES is with few problem
- openSUSE → released in 1999

## Other Distributions

There are many other specialized Linux distributions built for specific purposes:

- **Android** — Mobile OS based on Linux
- **Apache web Server** — Web server software
- **Social Media** — Platforms running on Linux
- **Weather Forecasting** — Climate analysis systems
- **DVRs** — Digital video recorders
- **Medical devices** — Healthcare monitoring systems

All these projects make extensive use of OSS tooling such as gcc, make, glib, and languages such as Python, perl, and Ruby.

## Linux History Overview

**Linux is open source.** Linux was initially developed on and for Intel x 86-based personal computer.

The philosophy: Linux was inspired by Unix, but it is not Unix.

### Key Facts

- Linux is inspired by Unix, but it is not Unix
- What OSS - Open Source System do you see?
- (1) Android, (2) Apache web Server, (3) Social Media, (4) Beach sign, (5) Weather Forecasting, (6) Personal filters services, (7) DVRs, (8) Medical devices

All these projects make extensive use of OSS tooling such as gcc, make, glib, and languages such as Python, perl, and Ruby.

## Linux Terminology Overview

When you start exploring Linux, which may be unfamiliar, such as distributions, boot loader, desktop environment, etc.

### Before the p

**Linux Terminology and Example**

- **(1) Kernel** — The Linux Kernel
- **(2) Distibution** — Collection of software making up a Linux based OS
- **(3) Boot Loader** — Initiates the Operating System, logs in the user, and starts the user's desktop environment
- **(4) Bootfile** — File System
- **(5) X Windows System** — Desktop Environment
- **(6) Desktop environment** — Commonly graphical desktop environment used for application launches

## Real-World Application

In my work:
- **CentOS/RHEL** is used in enterprise production environments
- **Ubuntu** is increasingly used in cloud and DevOps workflows
- Understanding distribution families helps when troubleshooting system-specific issues
- Different distributions use different package managers (apt vs yum) which affects how I manage systems

## Key Takeaways

✓ Linux distributions are collections of the Linux kernel + system tools
✓ Main families: Debian (Ubuntu, Linux Mint), Red Hat (CentOS, Fedora, RHEL), SUSE (openSUSE, SLES)
✓ Debian focuses on stability, Red Hat focuses on enterprise use
✓ Different distributions = different package managers and tools
✓ Understanding distribution families helps in system administration and troubleshooting
