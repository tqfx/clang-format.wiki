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
    curl -LOC- https://github.com/microsoft/vscode-cpptools/releases/download/v1.21.5/cpptools-$2.vsix
    ./7z -y e cpptools-$2.vsix extension/LLVM/bin/$1
    ./7z -y a $name.7z $1 -mx9
}
download clang-format alpine-arm64
download clang-format alpine-x64
download clang-format linux-arm64
download clang-format linux-arm32
download clang-format linux-x64
download clang-format macOS-arm64
download clang-format macOS-x64
download clang-format.exe windows-arm64
download clang-format.exe windows-x86
download clang-format.exe windows-x64
```
