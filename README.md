# multidof_recipes
Collection of forest recipes for multidof's software

# How to use
```
[sudo] pip3 install hhcm-forest
mkdir my_workspace && cd my_workspace
forest init
source setup.bash
forest add-recipes git@github.com:ADVRHumanoids/multidof_recipes.git --tag master
forest <recipe-name> -j 4 
```

*Note #1* to enable the *xeno flags*, you can use the command `forest -m xeno <recipe-name> -j 4`

*Note #2* to enable the xacro generation for robot repositories, you can use the command `forest -m xacro_gen <recipe-name> -j 4`

### Kokkos CPU and CUDA modes

`kokkos` defaults to OpenMP/Serial. Select CUDA for Kokkos and its optional
batched-kernel dependency with:

```bash
forest grow kokkos-kernels -m kokkos_cuda --clean -j 2
```

For Kokkos alone, use `forest grow kokkos -m kokkos_cuda --clean -j 2`.
`--clean` is needed when switching an existing build between CPU and CUDA,
because the C++ compiler changes to `nvcc_wrapper`. Both modes install into
the workspace prefix, so rebuild dependent projects after switching.
CUDA requires `nvcc` on PATH and a compatible host compiler. For the local
CUDA 12.0 toolkit with GCC 13 as the system default, select GCC 11 explicitly:

```bash
NVCC_WRAPPER_DEFAULT_COMPILER=/usr/bin/g++-11 \
  forest grow kokkos-kernels -m kokkos_cuda --clean -j 2
```

Kokkos detects the installed NVIDIA GPU at configuration time. On machines
without a visible GPU, pass an explicit architecture, for example
`--cmake-args Kokkos_ARCH_AMPERE86=ON` for an RTX 3060. Configure CUDA-dependent
C++ projects with the installed `install/bin/nvcc_wrapper` compiler as well.
