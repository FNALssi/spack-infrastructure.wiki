
# Division Requirements list

1. An experiment will have instructions re. how to setup a Spack runtime environment. These instructions will include:
	* How to setup the environment in a grid or interactive context.
	* How to use UPS products as Spack packages within a Spack environment.

2.  A user will be able to invoke a command that installs a set of Spack packages in a Spack package area. This will include:
	* Instructions for how to install pre-built packages from a buildcache.
 	* The ability to maintain version/binary compatibility with other installations of a particular release of software distribution.
	* The ability to install packages into a user-writable Spack package area while continuing to rely on already -- installed packages in one or more centrally installed areas.
3. A release manager will be able to assemble and deploy the Spack equivalent of a UPS "distribution" being assured that users installing the same distribution on other machines will be able to install consistent and binary-compatible environments.
4.  A developer of individual packages (e.g. art, larcoreobj, icarusalg, etc.) or groups thereof will be able to develop their package in an appropriately setup Spack development environment, relying on dependencies installed in their own or other Spack package areas while maintaining a consistent collection of binaries.

# How To

## Accessing Software

Let us consider the hypothetical "Hypot" experiment.  If an experiment Spack package area has been created in CVMFS or a locally mounted experiment network attached disk or CEPH area, such as 
* /cvmfs/hypot.opensciencegrid.org/packages
* /hypot/app/packages
* /cephfs/hypot/packages
You would simply source the `setup-env.sh` (or `setup-env.csh`) file in that application area, use `spack env list` to find a suitable Spack environment, and `spack env activate` to access it.  So for example, to use the CVMFS area for their experiment:
```
$ source /cvmfs/hypot.opensciencegrid.org/packages/setup-env.sh
$ spack env list
hypotcode_current  hypotcode_calibration hypotcode_nightly hypotcode_v1_2_3 ...
$ spack env activate hypotcode_current
$ hypotcode -c analyze.fcl file1.root
```
Those Spack environments may have multiple packages installed, including packages converted from UPS with `ups_to_spack`.

Or, alternately, packages can be accessed via `spack load` outside of a full environment, for testing or other purposes. 
```
$ source /cvmfs/hypot.opensciencegrid.org/packages/setup-env.sh
$ spack find hypotcode
-- linux-scientific7-x86_64_v2 / gcc@12.2.0 ---------------------
hypotcode@1.12.00  hypotcode@3.11.09 hypotcode@3.11.08 hypotcode@3.11.07
==> 4 installed packages
$ spack load hypotcode@3.11.08
$ hypotcode -c analyze.fcl file1.root
```
Again these can be either native Spack-built packages, or ones converted with ups_to_spack (you can tell which by using the `-N` argument to `spack find` to list the recipe namespace, converted UPS packages would have a `ups_to_spack` namespace.

## Package Installation

There are two kinds of package installs; installs from source code (especially builds you expect to then redistribute as binary packages) , and installs of  pre-built binary packages from a build cache.
We will recommend below that package areas be configured differently for these two tasks, and that the package areas that most users use (i.e. `/cvmfs/hypotcode.opensciencegrid.org/packages/`) be setup for the latter.
