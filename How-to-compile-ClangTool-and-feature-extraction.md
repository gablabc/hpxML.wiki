**install LLVM***
```
module load clang/6.0.0
module load cmake/3.9.0
wget http://releases.llvm.org/6.0.0/llvm-6.0.0.src.tar.xz
tar -xvf llvm-6.0.0.src.tar.xz
cd llvm-6.0.0.src/ && mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DLLVM_TARGETS_TO_BUILD="X86" ..
make -j
```

**Build Clang on Rostam**
```
export PATH=path/to/LLVM/llvm-6.0.0.src/build/bin/:$PATH
wget http://releases.llvm.org/6.0.0/cfe-6.0.0.src.tar.xz
tar -xvf cfe-6.0.0.src.tar.xz
cd cfe-6.0.0.src/ 
cd tools
mkdir extra && cd extra
wget http://releases.llvm.org/6.0.0/clang-tools-extra-6.0.0.src.tar.xz
tar -xvf clang-tools-extra-6.0.0.src.tar.xz
cp -r clang-tools-extra-6.0.0.src/* .
cd ../..
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j 
```

**Build ClangTool**
```
mkdir ../tools/extra/loop-convert
cp path/to/hpxML//ClangTool/LoopConvert.cpp ../tools/extra/loop-convert
cp path/to/hpxML/ClangTool/CMakeLists.txt ../tools/extra/loop-convert
echo 'add_subdirectory(loop-convert)' >> ../tools/extra/CMakeLists.txt
cmake ..
make loop-convert
```

Now that the loop-convert has been built, it is important to note that currently some sections must be commented in or out depending on if you want to do feature extraction for data generation or to convert a loop you want to optimize.

the executable is called using
```
path/to/cfe-6.0.0.src/build/bin/loop-convert main.cpp -- -Iinclude path/to/hpx path/to/Boost
```
If you are data generation mode this command will output the static features
If you are in loop convertion mode, this command will change any loop containing the policy `adaptive_chunk_size`

#Note adaptive_chunk-size if not defined and therefore the compiler will bring an error unless it is defined as an empty structure
```
namespace hpx { namespace parallel { struct adaptive_chunk_size {};}}
```