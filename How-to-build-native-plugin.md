OpenVDB native plugin 

## Mac

homebrew

```sh
# Install git, python3, cmake
brew install git
brew install python
brew install cmake

# install conan
pip install conan
```

## Windows

chocolatey

```powershell
# Install Chocolatey
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```

```powershell
# Install git, python3, cmake
# Need installargs when you install cmake  
choco install git
choco install python
choco install cmake --installargs ‘ADD_CMAKE_TO_PATH=System’ 

pip install conan
```