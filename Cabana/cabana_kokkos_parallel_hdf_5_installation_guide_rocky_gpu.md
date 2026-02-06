# Cabana + Kokkos + Parallel HDF5 + CUDA Installation Guide
## Rocky Linux (GPU)

This document describes a **clean, reproducible, and production-grade installation**
of **Kokkos**, **parallel HDF5**, and **Cabana** with **CUDA GPU support** on **Rocky Linux**.

This setup has been **validated in practice** with:

- Rocky Linux (RHEL-compatible)
- NVIDIA RTX 5080 (Blackwell, SM 12.0)
- CUDA Toolkit 13.x
- GCC / G++ 14.x
- OpenMPI
- Parallel HDF5
- Cabana + Kokkos (AoSoA, legacy views)

---

## 1. System Requirements

### Operating System
- Rocky Linux 8 / 9

### Hardware
- NVIDIA GPU (Ampere / Hopper / Blackwell)
- Verified here: **RTX 5080 (SM 12.0)**

### Required Tools

| Tool | Purpose |
|----|----|
| GCC / G++ (≥ 14) | Host C++ compiler |
| NVIDIA CUDA Toolkit (≥ 13) | GPU compilation (`nvcc`) |
| CMake (≥ 3.21) | Build system |
| OpenMPI | Required for parallel HDF5 |
| GNU Make | Build tool |

---

## 2. Compiler and CUDA Compatibility (IMPORTANT)

This setup intentionally uses **GCC 14**:

```bash
g++ --version
# g++ (GCC) 14.3.1
```

### Why this is OK

- CUDA **13.x officially supports GCC 14**
- Older CUDA versions (≤ 12.x) **do NOT support GCC 14**
- Therefore:

> **GCC 14 + CUDA 13 is the correct and supported combination**

---

## 3. Install System Packages

### 3.1 GCC

```bash
sudo dnf install -y gcc gcc-c++
```

Verify:
```bash
g++ --version
```

---

### 3.2 CUDA Toolkit

Install CUDA from NVIDIA (runfile or repo method).

Verify:
```bash
nvcc --version
```

Expected:
```
Cuda compilation tools, release 13.x
```

---

### 3.3 CMake

```bash
sudo dnf install -y cmake
```

---

### 3.4 MPI (OpenMPI)

```bash
sudo dnf install -y openmpi openmpi-devel
```

Add MPI to your environment:

```bash
export MPI_HOME=/usr/lib64/openmpi
export PATH=$MPI_HOME/bin:$PATH
export LD_LIBRARY_PATH=$MPI_HOME/lib64:$LD_LIBRARY_PATH
```

Verify:
```bash
which mpicc
mpicc --version
```

---

## 4. Environment Setup

Add to `~/.bashrc`:

```bash
export CC=/usr/bin/gcc
export CXX=/usr/bin/g++

export KOKKOS_INSTALL_DIR=/home/dineshadepu/life/softwares/ecp/kokkos/install
export HDF5_ROOT=/home/dineshadepu/life/softwares/ecp/hdf5
export PATH=$HDF5_ROOT/bin:$PATH
export CABANA_INSTALL_DIR=/home/dineshadepu/life/softwares/ecp/Cabana/build/install
```

Reload:
```bash
source ~/.bashrc
```

---

## 5. Build and Install Kokkos (CUDA + OpenMP)

### 5.1 Determine GPU Architecture

```bash
nvidia-smi --query-gpu=name,compute_cap --format=csv
```

Example:
```
NVIDIA GeForce RTX 5080, 12.0
```

Mapping:
- Compute capability: **12.0**
- Kokkos architecture: **BLACKWELL120**

---

### 5.2 Configure Kokkos

```bash
cmake .. \
  -D CMAKE_BUILD_TYPE=Release \
  -D CMAKE_INSTALL_PREFIX=$KOKKOS_INSTALL_DIR \
  -D CMAKE_CXX_COMPILER=g++ \
  -D CMAKE_CUDA_COMPILER=nvcc \
  -D Kokkos_ENABLE_SERIAL=ON \
  -D Kokkos_ENABLE_OPENMP=ON \
  -D Kokkos_ENABLE_CUDA=ON \
  -D Kokkos_ENABLE_CUDA_LAMBDA=ON \
  -D Kokkos_ENABLE_IMPL_VIEW_LEGACY=ON \
  -D Kokkos_ARCH_BLACKWELL120=ON \
  ..
```

Build & install:
```bash
make -j$(nproc)
make install
```

---

## 6. Build and Install Parallel HDF5

```bash
cmake .. \
  -DCMAKE_BUILD_TYPE=Release \
  -DHDF5_ENABLE_PARALLEL=ON \
  -DHDF5_BUILD_CPP_LIB=OFF \
  -DHDF5_BUILD_FORTRAN=OFF \
  -DCMAKE_INSTALL_PREFIX=$HDF5_ROOT \
  -DCMAKE_C_COMPILER=mpicc
```

```bash
make -j$(nproc)
make install
```

Verify:
```bash
h5pcc -showconfig | grep Parallel
```

---

## 7. Build and Install Cabana

```bash
cmake \
  -D CMAKE_BUILD_TYPE=Release \
  -D CMAKE_CXX_COMPILER=g++ \
  -D CMAKE_PREFIX_PATH="$KOKKOS_INSTALL_DIR" \
  -D CMAKE_INSTALL_PREFIX="$CABANA_INSTALL_DIR" \
  -D Cabana_REQUIRE_OPENMP=ON \
  -D Cabana_REQUIRE_HDF5=ON \
  -D Cabana_ENABLE_EXAMPLES=ON \
  -D Cabana_ENABLE_TESTING=OFF \
  -D Cabana_ENABLE_PERFORMANCE_TESTING=OFF \
  -D Cabana_REQUIRE_SILO=OFF \
  -D Cabana_REQUIRE_ARBORX=OFF \
  -D Cabana_REQUIRE_HEFFTE=OFF \
  ..
```

```bash
make -j$(nproc)
make install
```

---

## 8. Golden Rule

> **Use g++ as host compiler, nvcc for CUDA, CUDA ≥ 13 for GCC 14, and keep the toolchain consistent.**
