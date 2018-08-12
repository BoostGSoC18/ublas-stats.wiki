Hi, this wiki page lists down all my contributions to Boost uBLAS as part of my Google Summer of Code (GSoC) 2018 project -- **"Add statistics and machine learning functions to Boost.uBLAS"**

### Basic statistical functions
1. Create a new matrix unary operation class which returns a vector. This is required to support axis based methods. Commits - [802cd43](https://github.com/BoostGSoC18/ublas-stats/commit/802cd4396a9e9b94d41073178f4aca9ca62a3541), [189b6ed](https://github.com/BoostGSoC18/ublas-stats/commit/189b6ed840c51c03384ca1e3cad088223e03ab4d), [493dd9c](https://github.com/BoostGSoC18/ublas-stats/commit/493dd9cabf7a9e03f648dd6f0ef394d18eacdcac)
2. min and max, with axis support. Commits - [802cd43](https://github.com/BoostGSoC18/ublas-stats/commit/802cd4396a9e9b94d41073178f4aca9ca62a3541)
2. sum, with axis support. Commits - [db1245c](https://github.com/BoostGSoC18/ublas-stats/commit/db1245c94beb1b990bd9f213797c9c9d40fe5180)
4. mean, with axis support. Commits - [c4950ef](https://github.com/BoostGSoC18/ublas-stats/commit/c4950ef0587496d14d57f546213851577365a66d), [5feb08d](https://github.com/BoostGSoC18/ublas-stats/commit/5feb08d1e51e3d44d0a4d957392192847e2a6097)
5. mode, with axis support. Commits - [5058c80](https://github.com/BoostGSoC18/ublas-stats/commit/5058c802f29eb3a84465af5951f85972f5b3f9c0)
6. median, with axis support. Commits - [962b6e9](https://github.com/BoostGSoC18/ublas-stats/commit/962b6e9dc1a9581ad4b6ca4dd24ca73853a88495)
7. variance, with axis support. Commits - [dcb664e](https://github.com/BoostGSoC18/ublas-stats/commit/dcb664e452c89badc9bf9e50ece3c03e58322fee)
8. vector and matrix covariance. Commits - [fc1a290](https://github.com/BoostGSoC18/ublas-stats/commit/fc1a2901f9ef421a2875d035ccfdff63505e8981), [a8a722d](https://github.com/BoostGSoC18/ublas-stats/commit/a8a722d8b617527549f13692c543708ead462e2d)
9. Tests. Commits - [390eb3c](https://github.com/BoostGSoC18/ublas-stats/commit/390eb3c770263b9a4491b3ccd5f9e514766b15c0), [c6ee3fc](https://github.com/BoostGSoC18/ublas-stats/commit/c6ee3fc10104932dfcf99ec297ff36d164fff591)

### Histogram
* Prototype and implementation with fixed number of bin-edges. Commits - [74479b1](https://github.com/BoostGSoC18/ublas-stats/commit/74479b1437068a2c0eb31064e133921ef0ab3d38), [9cd0afd](https://github.com/BoostGSoC18/ublas-stats/commit/9cd0afdc0eea714190205022261401c92233a5c4)
* Support for custom bin-edges. Commits - [9760c42](https://github.com/BoostGSoC18/ublas-stats/commit/9760c421e2462f87d377d4758e8a85631766cd99)
* Add tests, remove bugs. Commits - [2119007](https://github.com/BoostGSoC18/ublas-stats/commit/2119007df245c525bd62142c58d91bcc66f60cf5), [e0b80a4](https://github.com/BoostGSoC18/ublas-stats/commit/e0b80a460b2256e20746d1741f2471e02411514c)

### KMeans [[code](https://github.com/BoostGSoC18/ublas-stats/tree/kmeans/include/boost/numeric/ublas/kmeans)]
* Prototype and basic implementation with random initialization. Commits - [5467b96](https://github.com/BoostGSoC18/ublas-stats/commit/5467b96926f4219b33ced98944a39a4297c4f8b8), [165b789](https://github.com/BoostGSoC18/ublas-stats/commit/165b7890d0741f11cba3d33d78ae1b35d164ac29), [ac8b466](https://github.com/BoostGSoC18/ublas-stats/commit/ac8b466db4105cc9606cf3508a3022d8e632d7d2)
* Add naive kmeans algorithm class. Commits - [6f3dbec](https://github.com/BoostGSoC18/ublas-stats/commit/6f3dbec351d499f2cd307ea2d01396d674e1b87a), [77d9d7f](https://github.com/BoostGSoC18/ublas-stats/commit/77d9d7fb19cc6eb3a646e15f4642a9ed4ad89d59)
* Add support for kmeans++ initialization. Commits - [157e554](https://github.com/BoostGSoC18/ublas-stats/commit/157e554a021092bef14ba21752d5e3623c8391e8)
* Add support for Bradley-Fayyad initialization. Commits - [a7d6f30](https://github.com/BoostGSoC18/ublas-stats/commit/a7d6f30358628019f3cd895f74c01e80b565307d)
* Add tests and remove bugs. Commits - [7b2346c](https://github.com/BoostGSoC18/ublas-stats/commit/7b2346c88fcda28f37f8915cc668627e2085c476), [4949971](https://github.com/BoostGSoC18/ublas-stats/commit/4949971b5e49c9e1468b74a9f8e1b491c15d4475)

### Principal Component Analysis (PCA) [[code](https://github.com/BoostGSoC18/ublas-stats/blob/pca/include/boost/numeric/ublas/pca.hpp)]
* Integrate GSoC 2015 eigensolver. Commits - [1d56042](https://github.com/BoostGSoC18/ublas-stats/commit/1d5604250550841241f560fd976ac03baa475632)
* Prototype and implementation. Commits - [205921d](https://github.com/BoostGSoC18/ublas-stats/commit/205921d421660674d945f216c2524f72ee509d50), [1105256](https://github.com/BoostGSoC18/ublas-stats/commit/1105256c2d645fe8cfa0f78676b5095e485ca1fa)

### Gaussian Mixture Model (GMM) [[code](https://github.com/BoostGSoC18/ublas-stats/tree/gmm/include/boost/numeric/ublas/gmm)]
* Prototype and basic implementation with random initialization. Commits - [f35e899](https://github.com/BoostGSoC18/ublas-stats/commit/f35e899385766752bd522d2c8cc398544119650e), [0af3817](https://github.com/BoostGSoC18/ublas-stats/commit/0af3817f99045e25ec05f67c995f2139037e8912)
* Implement expectation-maximization algorithm for GMMs. Commits - [4c60526](https://github.com/BoostGSoC18/ublas-stats/commit/4c60526f1110c5e1bbb7083ca2735f19e82e65b5)
* Add tests. Commits - [0af3817](https://github.com/BoostGSoC18/ublas-stats/commit/0af3817f99045e25ec05f67c995f2139037e8912), [7c98262](https://github.com/BoostGSoC18/ublas-stats/commit/7c982627c2eef15a2646de3ed6028e96034953a8)
* _[TODO]_ Some tests are still failing for GMM due to imperfect training on random initialization. Adding KMeans initialization to GMM may correct this as better initial set of parameters would be chsoen. This would require reworking the GMM class to support initialization policies as a template parameter, similar to the KMeans class.