# Adding new MPI Operation for Interpretation
As an illustration, I'm documenting steps required for supporting 
    MPI_Reduce

### Create a test example
```C
#include "_mpi.h"
//#include <stdio.h>

#pragma fuse seq(ccs, mcc, pt, cp, mv, cp, dp, mdv, mco, mdv)

void printf(char* str, int val) { }

int main(int argc, char* argv[]) {
  MPI_Init(&argc, &argv);
  int rank, sbuff, rbuff;
  MPI_Comm_rank(MPI_COMM_WORLD, &rank);
  sbuff = rank;
  MPI_Reduce(&sbuff, &rbuff, 1, MPI_INT, MPI_SUM, 0, MPI_COMM_WORLD);
  if(rank == 0) printf("rbuff=%d\n", rbuff);
  MPI_Finalize();
  return 0;
}
```
### Edit "_mpi.h" and add the prototype for the MPI operation
``` C
int MPI_Reduce(const void *sendbuf, void *recvbuf, int count, MPI_Datatype datatype,
               MPI_Op op, int root, MPI_Comm comm) {
  * recvbuf;
}
```
### Add the operation in mpi_utils.h/mpi_utils.C
Register the new operation in the MPICommOp class.
Create a type for it.
Add the necessary operations in ```class MPICommOp```
```
if(name.compare("MPI_Reduce") == 0) optype = MPICommOp::REDUCE;
```

### Add the supporting classes in mpi_utils.h/mpi_utils.C
```C++
  /***********************
   * MPIReduceOpCallSite *
   ***********************/
  class MPIReduceOpCallSite {
    const Function mpif_;
    SgFunctionCallExp* sgn;
  public:
    MPIReduceOpCallSite(const Function& mpif_, SgFunctionCallExp* sgn);
    SgNode* getReduceSBuffer();
    SgNode* getReduceRBuffer();
    SgNode* getReduceRootExpr();
  };
```
### Side-effects annotation in mpi_annotate_ast.C
```
else if(name.compare("MPI_Reduce") == 0){
  sgn->setAttribute("fuse:UnknowSideEffectsAttribute", new UnknownSideEffectsAttribute());
  annotateExprValueUnknown(argsList[1]);
}
```
### Transfer functions for analysis providing interpretations
### MPIDotValueAnalysis
1. At the exiting call site of MPI_Reduce (SgFunctionCallExp, index=2), add a transfer function that havocs the values of arguments modified by this MPI call
2. Assign the dot value the memory location which will be propagated to other processes using the MPI call