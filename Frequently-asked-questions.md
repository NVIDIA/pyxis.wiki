#### What is PMIx?
Check the [Slurm MPI Users Guide](https://slurm.schedmd.com/mpi_guide.html), Slurm is responsible for launching the tasks and `mpirun` is not needed.

#### How do I configure pyxis for multi-node workloads through [PMIx](https://slurm.schedmd.com/mpi_guide.html)?
Make sure you configure enroot with the extra PMIx hook, as described in [enroot configuration](https://github.com/NVIDIA/pyxis/wiki/Setup#enroot-configuration). It it doesn't work, check [slurmd configuration](https://github.com/NVIDIA/pyxis/wiki/Setup#slurmd-configuration)

#### Why is `MPI_Init` sometimes failing under PMIx?
Under a PMIx allocation, i.e. `srun --mpi=pmix`, you can only do a single `MPI_Init`. In other words, you can't have `srun` execute a script that launches multiple MPI applications in sequence.

Instead, you can save the container state with `--container-name` and then do multiple invocations of `srun`, one for each MPI application:
```
# From the login-node:
$ salloc -N2
$ srun --container-name=tf --container-image=tensorflow bash -c 'apt-get update && apt-get install -y ...'
$ srun --mpi=pmix --container-name=tf mpiapp1 ....
$ srun --mpi=pmix --container-name=tf mpiapp2 ....
```

#### Are there any known limitations when using PMIx under Slurm?
Under a PMIx allocation, you can only do a single `MPI_Init` (see [above](https://github.com/NVIDIA/pyxis/wiki/Frequently-asked-questions#why-is-mpi_init-sometimes-failing-under-pmix)).  
In addition, `MPI_Comm_spawn` is known to not be available with PMIx and Slurm.

#### Why am I not seeing the pyxis output when using `srun`?
This is a known issue in older versions of Slurm when using `srun --pty`. We recommend using at least Slurm 20.02.5 and pyxis 0.8.1 to solve this problem.

#### Can I use pyxis arguments with `sbatch`?
You can do `sbatch --container-image` with pyxis 0.12. It will run the sbatch script inside the container therefore you will not be able to use `srun` from within the containerized `sbatch` script.

#### Is there an equivalent to `-p`/`--publish` from Docker?
Enroot does not create a [network namespace](https://man7.org/linux/man-pages/man7/network_namespaces.7.html) for the container, so you don't need to "publish" ports like with Docker, it's no different than running outside the container or `--network=host`, but as a user you won't be able to listen on privileged ports (ports 1 to 1023 by default)