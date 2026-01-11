# Cabana + Kokkos + Parallel HDF5 Installation Guide (macOS)

This document describes a **clean, modern, and reproducible installation** of **Kokkos**, **parallel HDF5**, and **Cabana** on macOS, based exactly on the configuration you provided.  
It also lists **all required system packages** and how to install them.

---

## 1. System Requirements

### Operating System
- macOS (Intel or Apple Silicon)

### Required Tools
You must have the following available on your system **before** building anything:

| Tool | Purpose |
|----|----|
| Xcode Command Line Tools | C/C++ compiler (AppleClang) |
| CMake (>= 3.21 recommended) | Build system |
| MPI (OpenMPI) | Required for parallel HDF5 (`mpicc`) |
| GNU Make | Build tool |

---

## 2. Installing Required System Packages

### 2.1 Xcode Command Line Tools

```bash
xcode-select --install
```

Verify:
```bash
clang --version
```

---

### 2.2 Homebrew (if not already installed)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

---

### 2.3 CMake

```bash
brew install cmake
```

Verify:
```bash
cmake --version
```

---

### 2.4 MPI (OpenMPI)

Parallel HDF5 **requires MPI**. This provides `mpicc`, `mpicxx`, and `mpirun`.

```bash
brew install open-mpi
```

Verify:
```bash
which mpicc
mpicc --version
```

You should see something like:
```
/opt/homebrew/bin/mpicc
```

---

## 3. Environment Setup (.bashrc / .zshrc)

Add the following to your shell configuration file (`~/.bashrc` or `~/.zshrc`).

```bash
# Kokkos install prefix
export KOKKOS_INSTALL_DIR=/Users/dineshadepu/life/softwares/ecp/kokkos/install

# HDF5 for Cabana
export HDF5_ROOT=/Users/dineshadepu/life/softwares/ecp/hdf5
export PATH=$HDF5_ROOT/bin:$PATH

# Cabana install prefix
export CABANA_INSTALL_DIR=/Users/dineshadepu/life/softwares/ecp/Cabana/build/install
```

Reload:
```bash
source ~/.bashrc   # or source ~/.zshrc
```

---

## 4. Build and Install Kokkos

### 4.1 Why This Configuration Matters

Cabana **requires legacy Kokkos View behavior** for AoSoA support. Therefore:

- `Kokkos_ENABLE_IMPL_VIEW_LEGACY=ON` **is mandatory**
- OpenMP is enabled for CPU parallelism

---

### 4.2 Configure Kokkos

From the **Kokkos build directory**:

```bash
cmake .. \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=$KOKKOS_INSTALL_DIR \
  -DKokkos_ENABLE_OPENMP=ON \
  -DKokkos_ENABLE_SERIAL=ON \
  -DKokkos_ENABLE_IMPL_VIEW_LEGACY=ON
```

### 4.3 Build and Install

```bash
make -j$(sysctl -n hw.ncpu)
make install
```

---

## 5. Build and Install Parallel HDF5

### 5.1 Key Notes

- Built **with MPI** (`mpicc`)
- C++ HDF5 API is **disabled** (required for parallel builds)
- This configuration is **fully compatible with Cabana**

---

### 5.2 Configure HDF5

From the **HDF5 build directory**:

```bash
cmake .. \
  -DCMAKE_BUILD_TYPE=Release \
  -DHDF5_ENABLE_PARALLEL=ON \
  -DHDF5_BUILD_CPP_LIB=OFF \
  -DHDF5_BUILD_FORTRAN=OFF \
  -DCMAKE_INSTALL_PREFIX=$HDF5_ROOT \
  -DCMAKE_C_COMPILER=mpicc
```

### 5.3 Build and Install

```bash
make -j$(sysctl -n hw.ncpu)
make install
```

### 5.4 Verify Parallel HDF5

```bash
h5pcc -showconfig | grep Parallel
```

Expected:
```
Parallel HDF5: yes
```

---

## 6. Build and Install Cabana

### 6.1 Notes on Dependency Detection

- Kokkos is found via `CMAKE_PREFIX_PATH`
- HDF5 is found automatically via `HDF5_ROOT` and its CMake config files

---

### 6.2 Configure Cabana

From the **Cabana build directory**:

```bash
cmake \
  -D CMAKE_BUILD_TYPE=Release \
  -D CMAKE_PREFIX_PATH="$KOKKOS_INSTALL_DIR" \
  -D CMAKE_INSTALL_PREFIX="$CABANA_INSTALL_DIR" \
  -D Cabana_REQUIRE_OPENMP=ON \
  -D Cabana_ENABLE_EXAMPLES=ON \
  -D Cabana_ENABLE_TESTING=OFF \
  -D Cabana_REQUIRE_SILO=OFF \
  -D Cabana_REQUIRE_HDF5=ON \
  -D Cabana_ENABLE_PERFORMANCE_TESTING=OFF \
  -D Cabana_REQUIRE_ARBORX=OFF \
  -D Cabana_REQUIRE_HEFFTE=OFF \
  ..
```

### 6.3 Build and Install

```bash
make -j$(sysctl -n hw.ncpu)
make install
```

---

## 7. Final Verification

After installation, Cabana should report:

- OpenMP enabled
- Kokkos legacy View support enabled
- HDF5 enabled (parallel)

You can also check that Cabana examples link successfully.

---

## 8. Summary of Required Packages

| Package | How Installed |
|------|--------------|
| Xcode CLT | `xcode-select --install` |
| CMake | `brew install cmake` |
| OpenMPI | `brew install open-mpi` |
| Kokkos | Built from source |
| HDF5 (parallel) | Built from source |
| Cabana | Built from source |

---

## 9. Key Takeaways

- `Kokkos_ENABLE_IMPL_VIEW_LEGACY=ON` is **mandatory** for Cabana
- Parallel HDF5 **must not** enable the C++ API
- `HDF5_ROOT` is sufficient for CMake discovery
- This setup is aligned with **modern CMake + HPC best practices**

---

This installation layout is **clean, explicit, and future-proof**, and is well suited for Cabana-based HPC and particle simulation workflows.

