Welcome to the 1 wiki!
name: Build & Package Webots

on:
  push:
    tags:
      - 'v*.*.*'  # only run on version tags like v1.0.0
  workflow_dispatch:

jobs:
  package:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          submodules: recursive

      - name: Install Dependencies
        if: matrix.os == 'ubuntu-latest'
        run: |
          sudo apt update
          sudo apt install -y build-essential cmake git python3 python3-pip zip tar

        if: matrix.os == 'macos-latest'
        run: |
          brew update
          brew install cmake git python zip

        if: matrix.os == 'windows-latest'
        run: |
          choco install cmake git python3 7zip -y

      - name: Build
        run: |
          mkdir -p build
          cd build
          cmake .. -DCMAKE_BUILD_TYPE=Release
          cmake --build . --config Release -- -j$(nproc || 2)

      - name: Package
        run: |
          cd build/Release || cd build
          if [[ "$RUNNER_OS" == "Linux" ]]; then
            tar -czf webots-linux.tar.gz * 
          elif [[ "$RUNNER_OS" == "macOS" ]]; then
            tar -czf webots-macos.tar.gz *
          elif [[ "$RUNNER_OS" == "Windows" ]]; then
            7z a webots-windows.zip *
          fi

      - name: Upload Packages
        uses: actions/upload-artifact@v4
        with:
          name: webots-packages-${{ matrix.os }}
          path: |
            build/Release/webots-*.tar.gz
            build/Release/webots-*.zip
