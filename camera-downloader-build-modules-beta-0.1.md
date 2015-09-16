## Overview

The _camera-downloader-build-modules_ script is used to generate the modules/multiplexers table for rawdata-downloader.

## Dependencies

The _camera-downloader-build-modules_ has been validated under Ubuntu 14.04 LTS and comes with the following package dependencies : 

* __python2.7__

## Usage

The _camera-downloader-build-modules_ script expect the following parameters : 

    --mount-point       

    This allows to specify the mount point of the standard data directory
    structure on the local computer.

    --help               

    Shows script help.

## Demonstration

The standard usage of the script is illustrated as follows : 

    $ camera-downloader-build-modules --mount-point /some/path/

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

    $ make clean && make

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.