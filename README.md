# Multi-Container Runtime

A lightweight Linux container runtime in C with a long-running supervisor and a kernel-space memory monitor.

Read [`project-guide.md`](project-guide.md) for the full project specification.

---

## Getting Started

### 1. Fork the Repository

1. Go to [github.com/shivangjhalani/OS-Jackfruit](https://github.com/shivangjhalani/OS-Jackfruit)
2. Click **Fork** (top-right)
3. Clone your fork:

```bash
git clone https://github.com/<your-username>/OS-Jackfruit.git
cd OS-Jackfruit
```

### 2. Set Up Your VM

You need an **Ubuntu 22.04 or 24.04** VM with **Secure Boot OFF**. WSL will not work.

Install dependencies:

```bash
sudo apt update
sudo apt install -y build-essential linux-headers-$(uname -r)
```

### 3. Run the Environment Check

```bash
cd boilerplate
chmod +x environment-check.sh
sudo ./environment-check.sh
```

Fix any issues reported before moving on.

### 4. Prepare the Root Filesystem

```bash
mkdir rootfs-base
wget https://dl-cdn.alpinelinux.org/alpine/v3.20/releases/x86_64/alpine-minirootfs-3.20.3-x86_64.tar.gz
tar -xzf alpine-minirootfs-3.20.3-x86_64.tar.gz -C rootfs-base

# Make one writable copy per container you plan to run
cp -a ./rootfs-base ./rootfs-alpha
cp -a ./rootfs-base ./rootfs-beta
```

Do not commit `rootfs-base/` or `rootfs-*` directories to your repository.

### 5. Understand the Boilerplate

The `boilerplate/` folder contains starter files:

| File                   | Purpose                                             |
| ---------------------- | --------------------------------------------------- |
| `engine.c`             | User-space runtime and supervisor skeleton          |
| `monitor.c`            | Kernel module skeleton                              |
| `monitor_ioctl.h`      | Shared ioctl command definitions                    |
| `Makefile`             | Build targets for both user-space and kernel module |
| `cpu_hog.c`            | CPU-bound test workload                             |
| `io_pulse.c`           | I/O-bound test workload                             |
| `memory_hog.c`         | Memory-consuming test workload                      |
| `environment-check.sh` | VM environment preflight check                      |

Use these as your starting point. You are free to restructure the repository however you want — the submission requirements are listed in the project guide.

### 6. Build and Verify

```bash
cd boilerplate
make
```

If this compiles without errors, your environment is ready.

### 7. GitHub Actions Smoke Check

Your fork will inherit a minimal GitHub Actions workflow from this repository.

That workflow only performs CI-safe checks:

- `make -C boilerplate ci`
- user-space binary compilation (`engine`, `memory_hog`, `cpu_hog`, `io_pulse`)
- `./boilerplate/engine` with no arguments must print usage and exit with a non-zero status

The CI-safe build command is:

```bash
make -C boilerplate ci
```

This smoke check does not test kernel-module loading, supervisor runtime behavior, or container execution.

---

## What to Do Next

Read [`project-guide.md`](project-guide.md) end to end. It contains:

- The six implementation tasks (multi-container runtime, CLI, logging, kernel monitor, scheduling experiments, cleanup)
- The engineering analysis you must write
- The exact submission requirements, including what your `README.md` must contain (screenshots, analysis, design decisions)

Your fork's `README.md` should be replaced with your own project documentation as described in the submission package section of the project guide. (As in get rid of all the above content and replace with your README.md)

---

## Starter Implementation Notes

The current `boilerplate/` files contain a working starter implementation for the required project pieces:

- `engine.c` implements the long-running supervisor, CLI client, UNIX domain socket control path, `clone()`-based container launch, metadata tracking, stop/ps/logs/run commands, per-container pipes, bounded-buffer logging, and monitor `ioctl` registration.
- `monitor.c` implements `/dev/container_monitor`, a mutex-protected kernel linked list, periodic RSS checks, one-time soft-limit warnings, hard-limit `SIGKILL`, unregister, and module cleanup.
- `Makefile` builds user-space binaries with `make ci` and the kernel module with `make module` or `make`.

### Build

```bash
cd boilerplate
make ci
make module
```

Use `make ci` for GitHub Actions or quick local compile checks. Use `make` or `make module` inside your VM when kernel headers are installed.

### Rootfs Setup

```bash
cd boilerplate
mkdir -p rootfs-base
wget https://dl-cdn.alpinelinux.org/alpine/v3.20/releases/x86_64/alpine-minirootfs-3.20.3-x86_64.tar.gz
tar -xzf alpine-minirootfs-3.20.3-x86_64.tar.gz -C rootfs-base
cp -a rootfs-base rootfs-alpha
cp -a rootfs-base rootfs-beta
```

If you want to run the helper workloads inside containers, copy them into the rootfs:

```bash
cp memory_hog cpu_hog io_pulse rootfs-alpha/
cp memory_hog cpu_hog io_pulse rootfs-beta/
```

### Kernel Module

Secure Boot must be off.

```bash
sudo insmod monitor.ko
ls -l /dev/container_monitor
dmesg | tail
```

Unload it when finished:

```bash
sudo rmmod monitor
dmesg | tail
```

### Run The Supervisor

Container namespaces, `chroot`, and `/proc` mounting require root privileges:

```bash
cd boilerplate
sudo ./engine supervisor ./rootfs-base
```

Keep that terminal open. In another terminal:

```bash
cd boilerplate
sudo ./engine start alpha ./rootfs-alpha "/bin/sh -c 'echo hello from alpha; ps; sleep 5'"
sudo ./engine ps
sudo ./engine logs alpha
```

Run a foreground container:

```bash
sudo ./engine run beta ./rootfs-beta "/bin/sh -c 'echo beta start; sleep 2; echo beta done'"
```

Stop a running container:

```bash
sudo ./engine start alpha ./rootfs-alpha "/bin/sh -c 'while true; do echo tick; sleep 1; done'"
sudo ./engine stop alpha
sudo ./engine ps
sudo ./engine logs alpha
```

### Memory Limit Demo

The default soft limit is `40 MiB`; hard limit is `64 MiB`. You can override both:

```bash
sudo ./engine run alpha ./rootfs-alpha "/memory_hog 100" --soft-mib 20 --hard-mib 40
dmesg | tail -30
sudo ./engine ps
```

Expected behavior:

- The kernel module logs a soft-limit warning once.
- The kernel module sends `SIGKILL` after the hard limit is exceeded.
- The supervisor records the final state as `hard_limit_killed` when the process dies by `SIGKILL` without a user stop request.

### Design Choices To Mention In Your Report

- Control IPC uses a UNIX domain socket at `/tmp/mini_runtime.sock`. This is separate from the logging path.
- Logging IPC uses a pipe from each container to the supervisor.
- Producer threads read container pipes and push fixed-size chunks into a bounded pthread buffer.
- One consumer thread drains the bounded buffer and appends to `logs/<id>.log`.
- The log buffer uses one mutex plus `not_empty` and `not_full` condition variables. Producers block when the buffer is full, so log chunks are not intentionally dropped.
- Container metadata uses a separate mutex from the logging buffer so `ps`, `stop`, child reaping, and launch paths do not race.
- The kernel module uses a mutex because the timer callback calls helpers that may sleep or take references; a spinlock would be harder to justify safely in this implementation.
