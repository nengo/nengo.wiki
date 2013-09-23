_Reference: http://neuralensemble.org/docs/PyNN/installation.html_

### Common Prerequisites

> _Note_: The first command only works on Debian.

    sudo aptitude install mpich2
    * sudo apt-get install gsl-bin libgsl0-dev

_* Not required for NEURON_


## Installing NEURON

_Reference: http://www.neuron.yale.edu/neuron/static/download/compilestd_unix.html_

### Prerequisites

    sudo apt-get install ncurses-dev

### Download

[Download Page](http://www.neuron.yale.edu/neuron/download/getstd) (Direct Links: [nrn-7.3.tar.gz](http://www.neuron.yale.edu/ftp/neuron/versions/v7.3/nrn-7.3.tar.gz) and [iv-18.tar.gz](http://www.neuron.yale.edu/ftp/neuron/versions/v7.3/iv-18.tar.gz))

> _Note_: It is important that the extracted folders be moved to and installed from a set location, as shown below.

    cd ~/Downloads
    tar xzf nrn-7.3.tar.gz 
    tar xzf iv-18.tar.gz 
    mkdir ~/neuron
    mv nrn-7.3 ~/neuron/nrn
    mv iv-18 ~/neuron/iv

### Install GUI

    cd ~/neuron/iv
    ./configure --prefix=`pwd`
    make
    make install

### Install Core

    cd ~/neuron/nrn
    ./configure --prefix=`pwd` --with-nrnpython --with-paranrn
    make
    make install

### Modify PATH

Add the following lines to `~/.bashrc`:

> _Note_: CPU=x86_64 may need to be replaced by your architecture (check the iv/nrn folder)

    export CPU=x86_64
    export PATH=$PATH:$HOME/neuron/iv/$CPU/bin:$HOME/neuron/nrn/$CPU/bin 

Then run:

    source ~/.bashrc

### Install Python Package

    cd ~/neuron/nrn/src/nrnpython
    sudo python setup.py install

> _Note_: If you have already installed PyNN, then you need a clean reinstall of PyNN after installing NEURON in order to trigger certain mechanisms (see http://neuralensemble.org/trac/PyNN/ticket/232).

    sudo pip uninstall pyNN
    sudo pip install pyNN


## Installing NEST

_Reference: http://www.nest-initiative.org/index.php/Installation_

### Prerequisites

    sudo apt-get install libreadline-dev
    sudo easy_install numpy

### Download 

[Download Page](http://www.nest-initiative.org/index.php/Software:Download) (Direct Link: [nest-2.2.2.tar.gz](http://www.nest-initiative.org/download/gplreleases/nest-2.2.2.tar.gz))

    cd ~/Downloads
    tar xzf nest-2.2.2.tar.gz

### Install 

    mkdir nest-build
    cd nest-build
    ../nest-2.2.2/configure --prefix=$HOME/opt/nest --with-mpi
    make
    make install
    cd ../
    rm -rf nest-build

### Modify PATH

Add the following lines to `~/.bashrc`:

    export PATH=$PATH:$HOME/opt/nest/bin
    export PYTHONPATH=$HOME/opt/nest/lib/python2.7/site-packages:$PYTHONPATH

Then run:

    source ~/.bashrc


## Installing PCSIM

This one has been more problematic. Coming soon!


## Installing Brian

Todo


## Installing PyNN

    sudo pip install pyNN

> _Note_: NEURON must be installed before PyNN. See the final note under NEURON for more information.