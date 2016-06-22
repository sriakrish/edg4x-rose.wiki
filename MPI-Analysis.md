# Adding new MPI Operation for Interpretation
As an illustration, I'm documenting steps required for supporting 
    MPI_Reduce

1. Create a test example

```` #include "_mpi.h"````
````//#include <stdio.h>````

````#pragma fuse seq(ccs, mcc, pt, cp, mv, cp, dp, mdv, mco, mdv)````

````void printf(char* str, int val) { }````

````int main(int argc, char* argv[]) {````
  ````MPI_Init(&argc, &argv);````
  ````int rank, sbuff, rbuff;````
  ````MPI_Comm_rank(MPI_COMM_WORLD, &rank);````
  ````sbuff = rank;````
  ````MPI_Reduce(&sbuff, &rbuff, 1, MPI_INT, MPI_SUM, 0, MPI_COMM_WORLD);````
  ````if(rank == 0) printf("rbuff=%d\n", rbuff);````
  ````MPI_Finalize();````
  ````return 0;````
````}````

2. Add the operation in mpi_utils.h/mpi_utils.C