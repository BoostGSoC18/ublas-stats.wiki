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
9. Tests. Commits - [390eb3c](https://github.com/BoostGSoC18/ublas-stats/commit/390eb3c770263b9a4491b3ccd5f9e514766b15c0), [c6ee3fc](https://github.com/BoostGSoC18/ublas-stats/commit/c6ee3fc10104932dfcf99ec297ff36d164fff591), [e0b80a4](https://github.com/BoostGSoC18/ublas-stats/commit/e0b80a460b2256e20746d1741f2471e02411514c)