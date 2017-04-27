Xpetra is a general interface for both Epetra and Tpetra, the two packages providing parallel (MPI) sparse linear algebra capabilities to Trilinos. It follows the Tpetra interface and is Thyra compatible, it is used by MueLu and Zoltan2.
Xpetra has only object for Map, Matrix, Multivector. It is one to one with Tpetra except for BlockCrsTpetra object that are not available directly but there is an Xpetra wrapper around it.
Additional blocked operators are available in Xpetra. These operators are currently used to partition systems of equations based on the physics they represent. This can be extended to partition a system based on different criteria, however no overlapping is currently available.

You should use Xpetra only when you add new code in MueLu to avoid compatibility issues down the road. Use Factories to create object not constructors. The reason for this design is that factories have the ability to decide which underlying library has to be used in the instantiation of an object.

Tpetra has some Kokkos underneath it so you want to add Kokkos_DefaultNode.hpp
Xpetra_UseShortNames.hpp is used to define types for Matrix, Map, Multivector, etc… but already templates correctly. However be careful to be consistent if you decide to restrict yourself to a particular type while templating (see Semi-coarsening and Geometric coarsening that use '''double''' instead of '''Scalar''' for multivectors derived from coordinate quantities) as inconsistent templating will most likely generate error when Stokhos and Sacado are enabled.

Xpetra::CrsMatrix represents row matrices, MueLu wants Matrix objects (not CrsMatrix) so we have a wrapper: CrsMatrixWrap that does the conversion.