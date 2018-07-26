OpenVDB native plugin 

# Install Conan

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

# Build with Conan

```sh
# download plugin source code from github
git clone https://github.com/karasusan/OpenVDBForUnity.git

# create a folder to build
cd OpenVDBForUnity/Plugins
mkdir build
cd build

# execute conan command
conan install ..
conan source ..
conan build ..
```


