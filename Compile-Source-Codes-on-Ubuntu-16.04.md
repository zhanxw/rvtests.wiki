# Compile on [Ubuntu 16.04 LTS Xenial Xerus](http://releases.ubuntu.com/16.04/)

(Edited on September 15, 2017)

Enter the following commands to install prerequisite software and libraries:

    sudo apt-get update && \
    sudo apt-get install -y \
      wget \
      build-essential \
      gfortran \
      make \
      git \
      zlib1g-dev && \
    sudo apt-get clean

Then obtain RVTESTS source codes and compile:

    git clone https://github.com/zhanxw/rvtests
    cd rvtests
    make

After compilation, the executable file can be found under `rvtests/executable`.
You can start with:  
`rvtests/executable --help`
