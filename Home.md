Welcome to the mpi-examples wiki!

const int ndims = 3;

int main(int argc, char **argv) {
  MPI_Communicator comm_smp_flat, comm_smp_cart, comm_nodes_flat;
  int size, rank, size_smp;

  int res = MPI_Init(&argc, &argv);
  assert(res == 0);

  res = MPI_Comm_size(MPI_COMM_WORLD, &size);
  assert(res == 0);

  res = MPI_Comm_rank(MPI_COMM_WORLD, &rank);
  assert(res == 0);

  res = MPI_Comm_split_type(MPI_COMM_WORLD, MPI_COMM_TYPE_SHARED, 0, MPI_INFO_NULL, &comm_smp_flat);
  assert(res == 0);

  res = MPI_Comm_size(comm_smp_flat, &size_smp);
  assert(res == 0);

  int dims_smp[] = {0, 0, 0};
  int periods_smp[] = {0, 0, 0}; // non-periodic
  MPI_Dims_create(size_smp, ndims, dims_smp);
  MPI_Cart_create(comm_smp_flat, ndims, dims_smp, periods_smp, /*reorder*/ 1, &comm_smp_cart);
  MPI_Comm_free(&comm_smp_flat);
  MPI_Comm_rank(comm_smp_cart, &rank_smp);
  MPI_Cart_coords(comm_smp_cart, rank_smp, ndims, coords_smp);

  MPI_Allreduce(&size_smp, &size_smp_min, 1, MPI_INT, MPI_MIN, MPI_COMM_WORLD);
  MPI_Allreduce(&size_smp, &size_smp_max, 1, MPI_INT, MPI_MAX, MPI_COMM_WORLD);

  assert(size_smp_min == size_smp_max);

  MPI_Comm_split(MPI_COMM_WORLD, rank_smp, 0, &comm_nodes_flat);

  MPI_Comm_size(comm_nodes_flat, &size_nodes);
  int dims_nodes[] = {0, 0, 0};
  int periods_nodes[] = {1, 1, 1};
  MPI_Dims_create(size_nodes, ndims, dims_nodes);
  if(rank_smp == 0) {
    MPI_Cart_create(comm_nodes_flat, ndims, dims_nodes, periods_nodes, 1, &comm_nodes_cart);
    MPI_Comm_rank(comm_nodes_cart, &rank_nodes);
    MPI_Comm_free(&comm_nodes_cart);
  }
  MPI_Comm_free(&comm_nodes_flat);
  MPI_Bcast(&rank_nodes, 1, MPI_INT, 0, comm_smp_cart);
  MPI_Comm_slpit(MPI_COMM_WORLD, rank_smp, rank_nodes, &comm_nodes_flat);
  MPI_Cart_create(comm_nodes_flat, ndims, dims_nodes, periods_nodes, 0/*!*/, &comm_ndoes_cart);
  MPI_Cart_coords(comm_nodes_cart, rank_nodes, ndims, coords_nodes);
  MPI_Comm_free(&comm_nodes_flat);
}

