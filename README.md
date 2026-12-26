# Mori Disk Utility

The disk utility of the Mori desktop. It lists the internal and external disks and the attached disk images with their partitions and volumes, and shows each one's capacity, usage, connection and S.M.A.R.T. health.

It mounts, unmounts and ejects; erases a disk or volume as ext4, exFAT,
FAT32, NTFS, Btrfs or XFS, optionally encrypted, with a GUID or MBR
partition map; partitions a disk on a pie chart, adding, deleting and
resizing partitions in one plan; checks and repairs filesystems; unlocks,
locks and renames volumes; attaches, creates and makes images of disks and
volumes; and restores a volume or image onto another.

The disks come from UDisks2, whose own authorization asks for a password
where one is needed. The volumes and disk of the running system are never
erased, partitioned, repaired or unmounted.

No screenshot yet. `disk-utility.png` came with the repository from the upstream project, and the volume it lists is named "Cutefish". It is kept as an engineering reference, not as a picture of Mori OS.
Mori's own captures come once the Mori session boots - see [screenshots/README.md](screenshots/README.md).

## Dependencies

Disk Utility uses cutefish-toolkit, and UDisks2 at run time; GoogleTest
for the tests. Each format needs its tools, which are optional: a format
without them is offered disabled. e2fsprogs (ext4), exfatprogs (exFAT),
dosfstools (FAT32), ntfs-3g (NTFS), btrfs-progs (Btrfs), xfsprogs (XFS).

```sh
sudo apt install cmake udisks2 libgtest-dev
sudo apt install e2fsprogs exfatprogs dosfstools ntfs-3g btrfs-progs xfsprogs
```

## Build and install

```sh
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr ..
make
sudo make install
```

## Tests

```sh
cmake -DBUILD_TESTING=ON ..
make
dbus-run-session -- ctest --output-on-failure
```

## License

BSD-3-Clause; see [LICENSE](LICENSE).

## Part of Mori OS

Mori OS is a personal Linux distribution for people at home on a Mac. Its desktop
is derived from the [Cutefish](https://github.com/cutefishos) desktop, and this
repository is Mori's copy of
[`cutefishos/disk-utility`](https://github.com/cutefishos/disk-utility).

**What stays upstream's name, and why.** The code keeps the names it was written with: `cutefish_*` libraries and CMake targets, `org.cutefish.*` D-Bus services, Debian package names, desktop-entry identifiers. They are the interface other software already uses, so renaming them would break machines rather than make a point. The product name a person sees — the session, the menus, the about box, the ISO — is Mori's.

**Provenance.** No commit was rewritten and no licence header was changed during
the migration, so `git log` and `git blame` in this repository still name the
original authors. The licence terms of each component and the record of what Mori
is built on live in
[`mori-os`](https://github.com/Morii-OS/mori-os) — see
[docs/architecture.md](https://github.com/Morii-OS/mori-os/blob/main/docs/architecture.md)
for how the pieces fit.

**Build.** This repository is compiled and tested by Mori's own continuous
integration, the reusable workflows in
[`Morii-OS/.github`](https://github.com/Morii-OS/.github), against Mori sources on
every push and pull request.

**Status.** Mori CI builds it and runs its 301 tests on every push and pull request. Mori publishes no download yet - no APT repository, no signing key of its own, no ISO to install from - so the way to use it is to build it from source.

**Contributing.** [How to send a change](https://github.com/Morii-OS/.github/blob/main/CONTRIBUTING.md) - [build guide](https://github.com/Morii-OS/mori-os/blob/main/docs/building.md) - [where to ask](https://github.com/Morii-OS/.github/blob/main/SUPPORT.md)
