# Changelog

## Changes between 0.2 and 0.3

* Unittests work with more MPI implementations
* Some tests work with the NOMPI-Version
* NetCdfReader uses hyperslabs (reduces calls into the netCDF library)
* Rpath is now set in installed files
* Improvements to CMakeLists.txt (Fixes issues with libpng and netCDF)
* Refactoring
* Small changes in the interface (some const variables are renamed)
* NOMPI-Version is installed as libasagi_nompi.so (allows the user to install both version on the same machine)
* Minor Bugfixes (e.g. Problems with numeric precision)
