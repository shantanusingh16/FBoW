# Fast Bag of Words

**This is a modified version of [the Fast Bag of Words](https://github.com/stella-cv/FBoW) by [@stella-cv](https://github.com/stella-cv).**

FBoW (Fast Bag of Words) is an extremely optimized version of the [DBoW2](https://github.com/dorian3d/DBoW2)/[DBoW3](https://github.com/rmsalinas/DBow3) libraries.  
The library is highly optimized to speed up the Bag of Words creation using AVX,SSE and MMX instructions.  
In loading a vocabulary, FBoW is about 80x faster than DBoW2.  
In transforming an image into Bag of Words using on machines with AVX instructions, it is about 6.4x faster.


## Changes
- Added support to build for Mac ARM processor. (Patch for OpenMP homebrew support).
- Fixes for header imports and CMakeLists for tests and utils packages.
- Updated cmake version to 3.20.


## Build

### On Linux or Windows x86/amd64 platforms
```bash
$ git clone https://github.com/shantanusingh16/FBoW.git
$ cd FBoW && mkdir build && cd build
$ cmake \
  -DBUILD_TESTS=ON \
  -DBUILD_UTILS=ON \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=$PWD/install 
  ..
$ make
$ make install
```

### On Mac ARM platforms (Tested on M1, Ventura 13.6)
```bash
$ brew install libomp
$ git clone https://github.com/shantanusingh16/FBoW.git
$ cd FBoW && mkdir build && cd build
$ cmake \
  -DBUILD_TESTS=ON \
  -DBUILD_UTILS=ON \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=$PWD/install \
  -DCMAKE_PREFIX_PATH=/opt/homebrew \
  -DCMAKE_C_COMPILER=/opt/homebrew/opt/llvm/bin/clang \
  -DCMAKE_CXX_COMPILER=/opt/homebrew/opt/llvm/bin/clang++ \
  -DCMAKE_C_FLAGS="-I/opt/homebrew/opt/libomp/include -fopenmp=libomp" \
  -DCMAKE_CXX_FLAGS="-I/opt/homebrew/opt/libomp/include -fopenmp=libomp" \
  -DCMAKE_EXE_LINKER_FLAGS="-L/opt/homebrew/opt/libomp/lib -lomp" \
  -DCMAKE_SHARED_LINKER_FLAGS="-L/opt/homebrew/opt/libomp/lib -lomp" \
  -DCMAKE_MODULE_LINKER_FLAGS="-L/opt/homebrew/opt/libomp/lib -lomp" \
  ..
$ make
$ make install
```


## License

This software is distributed under MIT License.  
See the [LICENSE](./LICENSE).
