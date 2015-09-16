## Overview

The _camera-fastcal-generator-flips_ script is used to generate the horizontal/vertical flips table of camera sensors.

## Dependencies

The _camera-fastcal-generator-flips_ has been validated under Ubuntu 14.04 LTS and comes with the following package dependencies : 

* __python2.7__

## Usage

The _camera-fastcal-generator-flips_ script expect the following parameters : 

    --mount-point       

    This allows to specify the mount point of the standard data directory
    structure on the local computer.

    --mac-address

    This argument allows to specify the camera MAC address.

    --print

    Show generated file to STDOUT.

    --help               

    Shows script help.

## Demonstration

The standard usage of the script is illustrated as follows : 

    $ camera-fastcal-generator-flips --mount-point /some/path/ \
                               --mac-address AA:BB:CC:DD:EE:FF

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

    $ make clean && make

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.