# Compile on [RedHat Enterprise 7.4](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/7.4_Release_Notes/index.html)

(Edited on September 15, 2017)

Enter the following commands to install prerequisite software and libraries:

    sudo yum -y install epel-release
    sudo yum -y update
    sudo yum -y install \
      wget \
      bzip2 \
      gcc \
      gcc-c++ \
      gcc-gfortran \
      make \
      git \
      zlib-devel
    sudo yum clean all

Then obtain RVTESTS source codes and compile:

    git clone https://github.com/zhanxw/rvtests
    cd rvtests
    make

After compilation, the executable file can be found under `rvtests/executable`.
You can start with:  
`rvtests/executable --help`
