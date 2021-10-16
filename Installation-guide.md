# Prerequisites
*turBOT* is essentially a toolchain wrapper, and will require the installation of several prerequisites. Do note however that the solution was built for and with Linux in mind.

## ddisasm
Can be found [here](https://github.com/GrammaTech/ddisasm), with instructions for installation provided in the repository.

## Python 3.x
Should be installed through your package manager of choice.

### Debian/Ubuntu
```
# apt install python3
```

### Archlinux
```
# pacman -S python3
```

### CentOS
```
# yum install python3
```

## g++
Should be installed through your package manager of choice.

### Debian/Ubuntu
```
# apt install g++
```

### Archlinux
```
# pacman -S g++
```

### CentOS
```
# yum install gcc-c++
```

## git
Should be installed through your package manager of choice.

### Debian/Ubuntu
```
# apt install git
```

### Archlinux
```
# pacman -S git
```

### CentOS
```
# yum install git
```

# Preparing the binary
Using `git`, first clone the repository:

```
# ssh
git clone git@github.com:FranzTamani/turBOT.git

# https
git clone https://github.com/FranzTamani/turBOT.git
```

turBOT is primarily a Python script, located in the `/CLI` directory, and can be run simply through the `python` binary on your system. As an additional step you can run the provided `install.sh` script to install the script as a binary in `/usr/bin` by default. This will allow you to simply run the `turBOT` binary from any location on your system.

# Alternative Installations
## Docker Container
To use a pre configured Docker container with BOT and pre-requisite applications and tools installed, follow the [README](https://github.com/FranzTamani/turBOT/tree/main/Dockerfiles) inside turBOT/Dockerfiles
## AWS EC2 Instance
To use a pre configured AWS EC2 instance with BOT and pre-requisite application and tools installed, follow the [README](https://github.com/FranzTamani/turBOT/tree/main/testing-infra) inside turBOT/testing-infra