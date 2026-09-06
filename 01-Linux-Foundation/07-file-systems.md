# Chapter 7: File Systems & Storage

## What is a File System?

A file system is a method for storing and organizing files on storage devices. It defines how files are stored, accessed, and managed.

## Linux File System Hierarchy

Linux uses a hierarchical file system starting from root `/`:

- **/** — Root directory
- **/home** — User home directories
- **/etc** — Configuration files
- **/var** — Variable data (logs, temp files)
- **/tmp** — Temporary files
- **/usr** — User programs and libraries
- **/bin** — Essential commands
- **/lib** — Libraries
- **/boot** — Boot files and kernel

## Common Linux File Systems

| Filesystem | Characteristics | Use Case |
|---|---|---|
| **ext3** | Journaled, widely compatible | Traditional servers |
| **ext4** | Improved performance, larger file support | Modern standard |
| **XFS** | High performance, large files | Big data, high I/O |
| **Btrfs** | Advanced features, copy-on-write | Modern systems |
| **NTFS** | Windows filesystem | Interoperability |

## File Types and Permissions

Linux supports different file types:
- Regular files — Text, binary, executable files
- Directories — Folders containing files
- Symbolic links — Shortcuts to other files
- Device files — Hardware device access
- Pipes — Inter-process communication
- Sockets — Network communication

## File Permissions

Every file has three permission sets: owner, group, others.

Each set can have: read (r), write (w), execute (x).

```
chmod 755 filename    # rwxr-xr-x
chmod 644 filename    # rw-r--r--
```

**From my work:**
- Permission errors occur frequently in production
- Understanding chmod and chown is critical for system administration
- Misconfigured permissions can cause service failures

## Disk Management Commands

At work, I use these commands regularly:
- `df -h` — Check disk space usage
- `du -sh` — Directory size
- `mount/umount` — Mount filesystems
- `fsck` — Check filesystem integrity
- `lsblk` — List block devices

## Real-World Application

Understanding filesystems helps with:
- Troubleshooting disk space issues
- Fixing permission-related errors
- Optimizing I/O performance
- Planning storage capacity
- Recovering from filesystem corruption

## Key Takeaways

✓ Linux uses hierarchical file system starting from /
✓ Different filesystems suit different use cases
✓ File permissions control access and security
✓ Disk management is critical for system health
✓ Understanding filesystems is essential for production support
EOF
cat /home/claude/devops-learning-journey/01-Linux-Foundation/07-file-systems.md
Output

# Chapter 7: File Systems & Storage

## What is a File System?

A file system is a method for storing and organizing files on storage devices. It defines how files are stored, accessed, and managed.

## Linux File System Hierarchy

Linux uses a hierarchical file system starting from root `/`:

- **/** — Root directory
- **/home** — User home directories
- **/etc** — Configuration files
- **/var** — Variable data (logs, temp files)
- **/tmp** — Temporary files
- **/usr** — User programs and libraries
- **/bin** — Essential commands
- **/lib** — Libraries
- **/boot** — Boot files and kernel

## Common Linux File Systems

| Filesystem | Characteristics | Use Case |
|---|---|---|
| **ext3** | Journaled, widely compatible | Traditional servers |
| **ext4** | Improved performance, larger file support | Modern standard |
| **XFS** | High performance, large files | Big data, high I/O |
| **Btrfs** | Advanced features, copy-on-write | Modern systems |
| **NTFS** | Windows filesystem | Interoperability |

## File Types and Permissions

Linux supports different file types:
- Regular files — Text, binary, executable files
- Directories — Folders containing files
- Symbolic links — Shortcuts to other files
- Device files — Hardware device access
- Pipes — Inter-process communication
- Sockets — Network communication

## File Permissions

Every file has three permission sets: owner, group, others.

Each set can have: read (r), write (w), execute (x).

```
chmod 755 filename    # rwxr-xr-x
chmod 644 filename    # rw-r--r--
```

**From my work:**
- Permission errors occur frequently in production
- Understanding chmod and chown is critical for system administration
- Misconfigured permissions can cause service failures

## Disk Management Commands

At work, I use these commands regularly:
- `df -h` — Check disk space usage
- `du -sh` — Directory size
- `mount/umount` — Mount filesystems
- `fsck` — Check filesystem integrity
- `lsblk` — List block devices

## Real-World Application

Understanding filesystems helps with:
- Troubleshooting disk space issues
- Fixing permission-related errors
- Optimizing I/O performance
- Planning storage capacity
- Recovering from filesystem corruption

## Key Takeaways

✓ Linux uses hierarchical file system starting from /
✓ Different filesystems suit different use cases
✓ File permissions control access and security
✓ Disk management is critical for system health
✓ Understanding filesystems is essential for production support
