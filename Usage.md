## Overview
Pyxis being a SPANK plugin, the new command-line arguments it introduces are directly added to srun.
```
$ srun --help
...
      --container-image=[USER@][REGISTRY#]IMAGE[:TAG]|PATH
                              [pyxis] the image to use for the container
                              filesystem. Can be either a docker image given as
                              an enroot URI, or a path to a squashfs file on the
                              remote host filesystem.

      --container-mounts=SRC:DST[:FLAGS][,SRC:DST...]
                              [pyxis] bind mount[s] inside the container. Mount
                              flags are separated with "+", e.g. "ro+rprivate"

      --container-workdir=PATH
                              [pyxis] working directory inside the container
      --container-name=NAME   [pyxis] name to use for saving and loading the
                              container on the host. Unnamed containers are
                              removed after the slurm task is complete; named
                              containers are not. If a container with this name
                              already exists, the existing container is used and
                              the import is skipped.
      --container-save=PATH   [pyxis] Save the container state to a squashfs
                              file on the remote host filesystem.
      --container-mount-home  [pyxis] bind mount the user's home directory.
                              System-level enroot settings might cause this
                              directory to be already-mounted.

      --no-container-mount-home
                              [pyxis] do not bind mount the user's home
                              directory
      --container-remap-root  [pyxis] ask to be remapped to root inside the
                              container. Does not grant elevated system
                              permissions, despite appearances. (default)

      --no-container-remap-root
                              [pyxis] do not remap to root inside the container
```

## --container-image
This argument activates the Pyxis plugin and containerizes the submitted job. If no container registry is specified, the image will be pulled from [Docker Hub](https://hub.docker.com/):
```
$ srun --container-image=centos grep PRETTY /etc/os-release
PRETTY_NAME="CentOS Linux 8 (Core)"
```

You can pull the container image from any container registry, like you would do with the docker CLI:
```
$ srun --container-image nvcr.io/nvidia/pytorch:20.03-py3
```

You can use a squashfs file (from `--container-save` or [`enroot export`](https://github.com/NVIDIA/enroot/blob/master/doc/cmd/export.md)) by passing its path as the argument:
```
$ srun --container-image ~/ubuntu.sqsh
```
If this file is on a shared filesystem, this is is useful for avoiding to pull the same image on all nodes of your cluster.
