On Mac M3, install gfortran, netcdf, netcdf-fortran, and then set the NETCDF_ROOT as shown. Use the makefile in the "offline" branch.

brew install gcc
brew install netcdf
brew install netcdf-fortran
`export NETCDF_ROOT=/opt/homebrew`
