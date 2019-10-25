# Summary

These represent a range of features, including wrappers around or implementations of BLAS-like features and generic multidimensional array libraries.

Some of these projects are actively developed, some are relative static, while others are historical in nature.

## C++ Universe

* [Eigen](http://eigen.tuxfamily.org/index.php)
* [Armadillo](http://arma.sourceforge.net/)
* [Boost.uBLAS](https://www.boost.org/doc/libs/1_68_0/libs/numeric/ublas/doc/index.html)
* [Boost.MultiArray](https://www.boost.org/doc/libs/1_68_0/libs/multi_array/doc/index.html)
* [Blaze](https://bitbucket.org/blaze-lib/blaze)
* [Elemental](http://libelemental.org/)
* [TBLIS](https://github.com/devinamatthews/tblis/wiki)
* [Cyclops Tensor Framework (CTF)](http://solomon2.web.engr.illinois.edu/ctf/)
* [Kokkos View](https://github.com/kokkos/kokkos/wiki/View)
* [Kokkos Kernels](https://github.com/kokkos/kokkos-kernels)
* [Blitz++](https://github.com/blitzpp/blitz/wiki)
* [FreePOOMA](http://www.nongnu.org/freepooma/)
* [LAPACK++](https://math.nist.gov/lapack++/)
* [Matrix Template Library (MTL4)](http://www.mtl4.org/)
* [GLAS: Generic Linear Algebra Software ](http://glas.sourceforge.net/)
* [FLENS](http://apfel.mathematik.uni-ulm.de/~lehn/FLENS/index.html)
* [Seldon](http://seldon.sourceforge.net/)
* [taco](https://github.com/tensor-compiler/taco)
* [ALGLIB](http://www.alglib.net/) (also supports C# and Delphi)
* [OpenGL Mathematics (GLM)](https://glm.g-truc.net/)
* [Boost QVM: Quaternions, Vectors, Matrices](http://boostorg.github.io/qvm/)
* [linalg](https://github.com/sgorsten/linalg)
* [rarray](https://github.com/vanzonr/rarray)
* [ArrayFire](https://github.com/arrayfire/arrayfire)
* [xtensor](https://github.com/QuantStack/xtensor)
* [PyTorch C++ API](https://pytorch.org/cppdocs/)
* [iTensor](http://itensor.org/)
* [ChainerX](https://github.com/chainer/chainer/tree/master/chainerx_cc)


## Other Universes

* [Numpy](http://www.numpy.org/) (Python)
* [PETSc](https://www.mcs.anl.gov/petsc/) (C89-based, with Matlab, Fortran, and other language bindings)
* [BLIS](https://github.com/flame/blis) (C-based)
* [libflame](https://github.com/flame/libflame) (C-based)
* [LAPACK](http://www.netlib.org/lapack/index.html) (legacy Fortran)
* [ScaLAPACK](http://www.netlib.org/scalapack/) (legacy Fortran)
* [PLASMA](http://icl.cs.utk.edu/plasma/software/)
* [MAGMA](http://icl.cs.utk.edu/magma/)
* [MIR-GLAS](https://github.com/libmir/mir-glas) ([D](http://docs.glas.dlang.io/))
* [Matlab](https://www.mathworks.com/products/matlab.html)
* [Fortran 95+](http://fortranwiki.org/fortran/show/reshape) (sorry, I couldn't find a better website)
* [TensorFlow](https://github.com/tensorflow/tensorflow) (C and Python)
* [PyTorch](https://github.com/pytorch/pytorch) (Python)
* [Numba](https://github.com/numba/numba) (Python)

If you believe Wikipedia, see [this](https://en.wikipedia.org/wiki/Comparison_of_linear_algebra_libraries).

# Existing C++ Linear Algebra Projects Synopsis

I'd like us to give just a short synopsis of capabilities in existing C++ based Linear Algebra Libraries which address issues we listed as important for this project. I am mostly interested in design principles not completeness of math functionality.

## [Kokkos-Kernels](https://github.com/kokkos/kokkos-kernels)

Provides BLAS, Sparse and Graph kernels on node using Kokkos. As far as I know this may be the closest existing thing to what we want to do since it already incorporates a number of key concepts (such as that it is using multi dimensional arrays with layouts as input parameters and is valid for any scalar type combination). 
 
- C++ based interface using `Kokkos::View` (i.e. what `mdspan` is mostly based off). 
  - ```c++ 
    template<class AViewType,
         class XViewType,
         class YViewType>
    void gemv (const char trans[],
      typename AViewType::const_value_type& alpha, const AViewType& A,
      const XViewType& x, typename YViewType::const_value_type& beta, const YViewType& y);
    ```
- Can accept any Scalar type combination (i.e. AViewType, XViewType, YViewType can have different Scalar types)
- Can accept any layouts (e.g. XViewType can be a non-contigues subarray for example a row in a column major matrix)
- Is memory space aware. `Kokkos::View` has a memory space template parameter, which in `mdspan` could be incorporated via the `accessor_property`. Chooses execution mechanism (CUDA,OpenMP,etc.) based on memory space.
- Can call TPLs (MKL,CUBLAS etc.) if scalar type, data layout and memory space match the TPL capabilities.
- Starts to provide nested BLAS. e.g. calling BLAS with a CUDA-Block, or an OpenMP team of threads.  
    ```c++
     gemv(team_handle, 'N', alpha, A, x, beta, y);
    ```
- Biggest gap from our perspective (i.e. this activity here): no expression template stuff at this point, that means no kernel fusion other than the ones which are explicitly provided. 

## [Blitz++](https://github.com/blitzpp/blitz/wiki)
Blitz++ was the first C++ library to use expression templates and set the ground for other libraries like uBLAS. Expression templates are a mechanism to construct the algebraic expression syntax tree during compilation. The syntax tree is available to the library implementation for performing certain optimizations. The optimizations have been shown to directly rival Fortran array operation performance: [link](http://www.drdobbs.com/cpp/scientific-computing-c-versus-fortran/184410315). Most of the popular high performing C++ linear algebra libraries today use an expression templates mechanism.