# fips-image-create

This is a collection of scripts to build FIPS enabled images for multiple operating systems and packages.

## Quick Start 
To create a debian13 image with the latest openssl 3.5 version, use the command
```
./build_image debian:13 openssl 3.5
```

This command will
1. use `debian:13` as the BASE_IMAGE,
1. download and expand the latest release package constrained by the version number (if provided),
1. apply patches if present,
1. compile, and
1. create a docker image

Be respectful and kind to to your neighbors.
