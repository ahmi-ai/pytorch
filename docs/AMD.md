## GFX1250

依賴項：
* ROCm-7.14+:
  ```bash
  wget https://repo.radeon.com/rocm/installer/rocm-runfile-installer/rocm-rel-7.14/rocm-installer-7.14.0-6.run
  bash rocm-installer-7.14.0-6.run gfx=gfx950,gfx1250 rocm compo=core,core-sdk,core-dev,dev-tools,opencl
  ```
* TensileLibrary for gfx1250
  see https://github.com/ROCm/rocm-libraries/blob/develop/projects/hipblaslt/CONTRIBUTING.md#device-libraries-tensile-required-for-matmul-tests
  ```bash
  git clone https://github.com/ROCm/rocm-libraries develop
  cd projects/hipblaslt
  cmake -B build -S . -DPython_EXECUTABLE="$(pwd)/.venv/bin/python" -DPython3_EXECUTABLE="$(pwd)/.venv/bin/python" -D GPU_TARGETS=gfx1250 -D CMAKE_BUILD_TYPE=Release -D CMAKE_CXX_COMPILER=/opt/rocm/bin/amdclang++ -D CMAKE_C_COMPILER=/opt/rocm/bin/amdclang -D CMAKE_PREFIX_PATH=/opt/rocm
  cmake --build build -j$(nproc) --target tensilelite-device-libraries
  cmake --install build
  ```
* Build `rocjitvm`:
  ```bash
  git clone https://github.com/ROCm/rocm-systems
  cd emulation/rocjitsu
  # 安装 g++-13:
  sudo apt update
  sudo apt install software-properties-common
  sudo add-apt-repository ppa:ubuntu-toolchain-r/test
  sudo apt update
  sudo apt install gcc-13 g++-13
  # 验证 g++/gcc 版本:
  g++ --version
  gcc --version
  # Build rocjit vm:
  CC=clang CXX=clang++ cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
  cmake --build build -j$(nproc)


  # 設置 rocjit 環境變量:
  export ROCJIT_PATH=/Projects/rocm-systems/emulation/rocjitsu
  # 添加 PATH，并设置 rocjitvm alias：
  export PATH="$ROCJIT_PATH/build/tools/rocjitsu:$PATH"
  export RJ_CONFIG=$ROCJIT_PATH/configs/gfx1250.json
  alias rocjitvm="rocjitsu --config $RJ_CONFIG"
  ```
* Build PyTorch with GFX1250 support:
  ```bash
  # see https://github.com/pytorch/pytorch#from-source
  MAX_JOBS=52 DEBUG=0 USE_KINETO=0 USE_MSLK=0 BUILD_TEST=1 PYTORCH_ROCM_ARCH="gfx950;gfx1250"  pip install --no-build-isolation -v -e .
  ```
* 運行 PyTorch GFX1250 Simulation:
  ```bash
  rocjitvm -- python
  >>> import torch
  >>> A = torch.randn((16,16), device="cuda")
  >>> B = torch.randn((16,16), device="cuda")
  >>> torch.allclose((A@B).cpu(), A.cpu()@B.cpu())
  ```

