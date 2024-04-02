Welcome to the clang-format wiki!

```bash
#!/usr/bin/env bash
rm -rf *.7z
set -x
curl -LOC- https://github.com/p7zip-project/p7zip/releases/download/v17.05/linux-p7zip.zip
unzip -o linux-p7zip.zip
download()
{
    name=$3
    if [ -z $3 ]; then name=$2; fi
    curl -LOC- https://github.com/microsoft/vscode-cpptools/releases/download/v1.20.0/cpptools-$2.vsix
    ./7z -y e cpptools-$2.vsix extension/LLVM/bin/$1
    ./7z -y a $name.7z $1 -mx9
}
download clang-format alpine-aarch64
download clang-format alpine
download clang-format linux-aarch64
download clang-format linux-armhf
download clang-format linux
download clang-format osx-arm64
download clang-format osx
download clang-format.exe win-arm64 windows-arm64
download clang-format.exe win32 windows-x86
download clang-format.exe win64 windows-x64
```
