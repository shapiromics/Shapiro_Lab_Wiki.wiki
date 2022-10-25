If you want to run a single job with >64 cores on Narval that can be complicated due as memory cannot be shared easily between different nodes (and 64 cores is the number of cores per node). 

There are ways to get around this, for example this is how you could run commands with GNU parallel over 5 nodes, with 64 cores on each node (so 320 in total):

```
#!/bin/bash
#SBATCH --time=72:00:00
#SBATCH --mem-per-cpu=4G
#SBATCH --nodes=5
#SBATCH --ntasks-per-node=64
#SBATCH --mail-type=ALL


scontrol show hostname > ./node_list_${SLURM_JOB_ID}

cd /home/gdouglas/projects/def-shapiro/gdouglas/panaroo_phylotype_ortholog_fastas

cat /home/gdouglas/projects/def-shapiro/gdouglas/cmds/prank_cmds.sh | parallel -j 64 --sshloginfile /home/gdouglas/projects/def-shapiro/gdouglas/cmds/node_list_${SLURM_JOB_ID} --workdir $PWD 'bash prank_modules.sh; {}'
```

*Where prank_modules.sh contains:*
```
module load StdEnv/2020  gcc/9.3.0
module load prank/170427
```