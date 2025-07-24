`athelas` using some C++23 features that are only available after GCC 14.0.0. While this is simple on most Linux systems, HPC clusters tend to be slow to update, so it is possible that installing a modern GCC will be required. Fortunately that is a simple process, although perhaps a long one (for the computer).

# 0. Prerequisites
- Dependencies: The following dependencies should be available:
  - GCC 13 or higher (to bootstrap the new GCC)
   - zstd (for compression support during LTO; can be loaded or installed)
     - This is technically optional
   - libunwind might be required if not loaded by default

## zstd
This should be available on your system already, or through your package manager, or available as a module.
If not, follow these steps to install from source:
```bash
# Clone the zstd repository
cd $HOME/src
git clone https://github.com/facebook/zstd.git
cd zstd


# Build and install zstd
make -j2
make PREFIX=$HOME/apps/zstd install

export ZSTD_HOME=$HOME/path/to/zstd
export CPPFLAGS="-I$ZSTD_HOME/include"
export LDFLAGS="-L$ZSTD_HOME/lib"
```

# 1. Download the source
Note: change the directories below as needed.
```bash
export GCC_VERSION=14.1.0 # Change as needed.
export INSTALL_DIR=$HOME/local/gcc/$GCC_VERSION
export BUILD_DIR=$HOME/local/build/gcc-$GCC_VERSION

# Create directories for the build and installation
mkdir -p $INSTALL_DIR $BUILD_DIR
cd $BUILD_DIR

# Download GCC source
wget https://ftp.gnu.org/gnu/gcc/gcc-$GCC_VERSION/gcc-$GCC_VERSION.tar.xz
tar -xf gcc-$GCC_VERSION.tar.xz
cd gcc-$GCC_VERSION

# Download dependencies (GMP, MPFR, MPC, ISL)
./contrib/download_prerequisites
```

# 2. Configure and build GCC
```bash
mkdir build && cd build

../configure \
  --prefix=$INSTALL_DIR \
  --enable-languages=c,c++,fortran \
  --disable-multilib \
  CFLAGS="-I$ZSTD_HOME/include" \
  LDFLAGS="-L$ZSTD_HOME/lib"
```
Note: you can build without zstd by adding `--without-zstd`.

Now make GCC
```bash
make -j16    # Adjust as needed
make install # Install GCC 
```

# 3. Add a modulefile (Optional)
We can create a modulefile for use with Lmod so that we can treat our new GCC as a local module just for us.
```bash
mkdir -p $HOME/modulefiles/gcc
cat <<EOF > $HOME/modulefiles/gcc/$GCC_VERSION
#%Module1.0
proc ModulesHelp { } {
    puts stderr "GCC $GCC_VERSION"
}
module-whatis "GCC $GCC_VERSION"

prepend-path PATH $INSTALL_DIR/bin
prepend-path LD_LIBRARY_PATH $INSTALL_DIR/lib64
prepend-path LD_LIBRARY_PATH $INSTALL_DIR/lib
prepend-path MANPATH $INSTALL_DIR/share/man
setenv CC $INSTALL_DIR/bin/gcc
setenv CXX $INSTALL_DIR/bin/g++
EOF
```
And then add the module
```bash
module use $HOME/modulefiles
module load gcc/$GCC_VERSION
```

# 4. Verify
Lastly, check that you can use the new GCC: `gcc --version` should list 14.1.0.
