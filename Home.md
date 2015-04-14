## Overview

Camera pointcloud procedures

## Dependencies

pointcloud-procedures has been tested on Ubuntu 14.04 LTS and comes with the following package dependencies:

* __[openMVG](https://github.com/baritone/openMVG)__ : *Git repository*
* __[cmvs & pmvs](https://github.com/pmoulon/CMVS-PMVS)__ : *Git repository*
* __[gnoproj](https://github.com/FoxelSA/gnoproj)__ : *Git repository*
* __[listOMVG](https://github.com/FoxelSA/listOMVG)__ : *Git repository*
* __[pychecktiff](https://github.com/FoxelSA/pychecktiff)__ : *Git repository*
* __parallel__ : *sudo apt-get install parallel*
* __imagemagick__ : *sudo apt-get install imagemagick*

## Installation

Clone the repository using the following command:

    $ git clone --recursive https://github.com/F0x06/pointcloud-procedures.git

Cd to cloned repository

    cd pointcloud-procedures

Compile pointcloud-procedures

    make all