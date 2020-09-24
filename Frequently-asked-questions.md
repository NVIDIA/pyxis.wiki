#### How do I configure pyxis for multi-node workloads through [PMIx](https://slurm.schedmd.com/mpi_guide.html)?
Make sure you configure enroot with the extra PMIx hook, as described in [enroot configuration](https://github.com/NVIDIA/pyxis/wiki/Setup#enroot-configuration). It it doesn't work, check [slurmd configuration](https://github.com/NVIDIA/pyxis/wiki/Setup#slurmd-configuration)

#### Why am I not seeing the pyxis output when using `srun`?
This is a known limitation in older versions of Slurm when using `srun --pty`. We recommend using at least Slurm 20.02.5 and pyxis 0.8.1 to solve this issue.

