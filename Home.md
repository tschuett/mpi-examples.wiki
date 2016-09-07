Welcome to the mpi-examples wiki!

MPICH_MAX_THREAD_SAFETY=multiple

module sw PrgEnv-cray PrgEnv-intel
module sw craype-mic-knl craype-sandybridge
module load cray-memkind
./configure
module sw craype-sandybridge craype-mic-knl
make
