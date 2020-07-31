## enroot configuration

Pyxis is using the enroot container utility, and relies on the enroot system configuration for most of its behavior. The system administrator should therefore customize this configuration for their cluster. This is achieved by setting environment variables and enabling or disabling hooks:
* [enroot configuration](https://github.com/NVIDIA/enroot/blob/v3.1.0/doc/configuration.md)
* [enroot standard hooks](https://github.com/NVIDIA/enroot/blob/master/doc/standard-hooks.md)
* [enroot extra hooks](https://github.com/NVIDIA/enroot/tree/v3.1.0/conf/hooks/extra) for PMIx and PyTorch multi-node support.

The extra hooks are not enabled by default as they are stored in a separate directory. Move them to the main hook directory to enable them:
```
$ sudo cp /usr/share/enroot/hooks.d/50-slurm-pmi.sh /usr/share/enroot/hooks.d/50-slurm-pytorch.sh /etc/enroot/hooks.d
```

## enroot configuration (example)
Here is an example of an enroot configuration file for a cluster:
```
$ cat /etc/enroot/enroot.conf
ENROOT_RUNTIME_PATH /run/enroot/user-$(id -u)
ENROOT_CACHE_PATH /raid/enroot-cache/group-$(id -g)
ENROOT_DATA_PATH /tmp/enroot-data/user-$(id -u)
ENROOT_SQUASH_OPTIONS -noI -noD -noF -noX -no-duplicates
ENROOT_MOUNT_HOME n
ENROOT_RESTRICT_DEV y
ENROOT_ROOTFS_WRITABLE y
```
* `ENROOT_RUNTIME_PATH` is the working directory for enroot, it is recommended to use a [`tmpfs`](https://en.wikipedia.org/wiki/Tmpfs) (RAM).
* `ENROOT_CACHE_PATH` is where docker layers are stored, it is recommended to use persistent local storage.
* `ENROOT_DATA_PATH` is the directory where the filesystems of running containers are stored. If your compute nodes have sufficient memory, it is recommended to use a `tmpfs` for faster container start. Note that `/tmp` is not a `tmpfs` by default on Ubuntu, but that's the case on our cluster. 
* `ENROOT_SQUASH_OPTIONS` controls the compression parameters for squashfs files.  
In our case we disable compression since squashfs files are used only as an intermediate image format when importing a container image.
* `ENROOT_MOUNT_HOME n` disables mounting the home directories of users by default in containers. It can still be mounted with [`--container-mount-home`](https://github.com/NVIDIA/pyxis/wiki/Usage#--no-container-mount-home)
* `ENROOT_RESTRICT_DEV y` isolates device files inside the container by default. This is useful if you want to allow users to use `NVIDIA_VISIBLE_DEVICES` to only have some GPUs be accessible inside their containers.
* `ENROOT_ROOTFS_WRITABLE y` makes the containers writable by default, so that users can install additional packages if needed.

## Slurm configuration
Pyxis and enroot can be used with exclusive (`OverSubscribe=EXCLUSIVE`) or shared node access in Slurm. It is simpler to start with a setup using exclusive node access.

The default value of `PlugStackConfig` should work fine if you follow the [installation steps](https://github.com/NVIDIA/pyxis/wiki/Installation), but you might want to set it explicitly if you run other plugins, see [bug 9081](https://bugs.schedmd.com/show_bug.cgi?id=9081):
```
PlugStackConfig=/etc/slurm/plugstack.conf 
```

## Slurm prolog/epilog
Depending on your enroot configuration, you might need a custom Slurm prolog to ensure that the configured enroot directories are available.

For instance, here is a template for a Slurm prolog script that creates and set permissions for the enroot directories:  
https://github.com/NVIDIA/deepops/blob/20.06/roles/slurm-perf/templates/etc/slurm/prolog.d/50-all-enroot-dirs

## Slurm plugstack configuration