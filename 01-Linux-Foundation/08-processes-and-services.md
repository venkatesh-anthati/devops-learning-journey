# Chapter 8: Processes & System Services

## What is a Process?

A process is an instance of a program that is currently running on the system. Every running program is a process, and each process has a unique process ID (PID).

## Process Management Commands

From my daily work monitoring production systems:

- **ps** — List processes (`ps aux` shows all processes)
- **top** — Real-time process monitoring
- **kill** — Terminate a process (`kill -9 PID` for forced termination)
- **bg/fg** — Background and foreground job management
- **htop** — Interactive process manager

## Process States

Processes can be in different states:
- **Running** — Currently executing
- **Sleeping** — Waiting for resources
- **Stopped** — Paused, can be resumed
- **Zombie** — Terminated but parent hasn't cleaned up

## System Services & Daemons

System services (daemons) are background processes that provide functionality:
- **httpd** — Web server
- **mysqld** — Database server
- **sshd** — SSH server
- **systemd** — System service manager

### Managing Services with Systemd

```bash
systemctl start service-name       # Start service
systemctl stop service-name        # Stop service
systemctl restart service-name     # Restart service
systemctl enable service-name      # Auto-start on boot
systemctl status service-name      # Check service status
```

## Init System

The init system is the first process (PID 1) started by the kernel. It:
- Starts all other system services
- Manages service dependencies
- Handles system shutdown

**Modern Linux uses systemd** — Replaces older init systems like SysVinit.

## Real-World Application

In my production work:
- Monitoring processes using `top` to find CPU/memory hogs
- Restarting crashed services with systemctl
- Checking service status during incidents
- Managing service dependencies during deployments
- Using `ps aux` to find process details

## Troubleshooting Process Issues

Common issues and solutions:
- **Process consuming too much CPU** — Use `top` to identify, then restart or optimize
- **Out of memory** — Kill non-essential processes to free memory
- **Service won't start** — Check logs in `/var/log`
- **Zombie processes** — Kill parent process or reboot

## Key Takeaways

✓ Process is an instance of a running program with unique PID
✓ systemd is the modern init system for managing services
✓ Process monitoring is critical for production system health
✓ Understanding process states helps in troubleshooting
✓ Service management is essential for DevOps/SRE work
EOF
cat /home/claude/devops-learning-journey/01-Linux-Foundation/08-processes-and-services.md
Output

# Chapter 8: Processes & System Services

## What is a Process?

A process is an instance of a program that is currently running on the system. Every running program is a process, and each process has a unique process ID (PID).

## Process Management Commands

From my daily work monitoring production systems:

- **ps** — List processes (`ps aux` shows all processes)
- **top** — Real-time process monitoring
- **kill** — Terminate a process (`kill -9 PID` for forced termination)
- **bg/fg** — Background and foreground job management
- **htop** — Interactive process manager

## Process States

Processes can be in different states:
- **Running** — Currently executing
- **Sleeping** — Waiting for resources
- **Stopped** — Paused, can be resumed
- **Zombie** — Terminated but parent hasn't cleaned up

## System Services & Daemons

System services (daemons) are background processes that provide functionality:
- **httpd** — Web server
- **mysqld** — Database server
- **sshd** — SSH server
- **systemd** — System service manager

### Managing Services with Systemd

```bash
systemctl start service-name       # Start service
systemctl stop service-name        # Stop service
systemctl restart service-name     # Restart service
systemctl enable service-name      # Auto-start on boot
systemctl status service-name      # Check service status
```

## Init System

The init system is the first process (PID 1) started by the kernel. It:
- Starts all other system services
- Manages service dependencies
- Handles system shutdown

**Modern Linux uses systemd** — Replaces older init systems like SysVinit.

## Real-World Application

In my production work:
- Monitoring processes using `top` to find CPU/memory hogs
- Restarting crashed services with systemctl
- Checking service status during incidents
- Managing service dependencies during deployments
- Using `ps aux` to find process details

## Troubleshooting Process Issues

Common issues and solutions:
- **Process consuming too much CPU** — Use `top` to identify, then restart or optimize
- **Out of memory** — Kill non-essential processes to free memory
- **Service won't start** — Check logs in `/var/log`
- **Zombie processes** — Kill parent process or reboot

## Key Takeaways

✓ Process is an instance of a running program with unique PID
✓ systemd is the modern init system for managing services
✓ Process monitoring is critical for production system health
✓ Understanding process states helps in troubleshooting
✓ Service management is essential for DevOps/SRE work
