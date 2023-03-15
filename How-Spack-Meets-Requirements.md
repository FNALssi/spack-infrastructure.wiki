
# Division Requirements list

1. An experiment will have instructions re. how to setup a Spack runtime environment. These instructions will include:
	* How to setup the environment in a grid or interactive context.
	* How to use UPS products as Spack packages within a Spack environment.

2.  A user will be able to invoke a command that installs a set of Spack packages in a Spack package area. This will include:
	* Instructions for how to install pre-built packages from a buildcache.
 	* The ability to maintain version/binary compatibility with other installations of a particular release of software distribution.
	* The ability to install packages into a user-writable Spack package area while continuing to rely on already-installed packages in one or more centrally installed areas.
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

### Installing pre-built packages

If you have a package area created, installing pre-built packages and their dependencies is easy.  You use `spack buildcache list` to find what packages are available on your build-cache(s), and `spack buildcache install` to install and relocate them.  Finally, we want to take several of those packages and group them into a Spack "environment" for our experimenters to use.  Because Spack really prefers microarchitecture-specific packages, and we at Fermilab tend to build and distribute generic x86_64v2 binaries to have them compatible with a wide variety of grid worker nodes, etc. we have to specify a few extra flags on some of those command lines.  
Note that we will specify the packages by their unique hashes on the install.
Continuing with our hypothetical "Hypot" experiment, this looks like:

```
$ source /cvmfs/hypot.opensciencegrid.org/packages/setup-env.sh
$ spack buildcache list -al gcc
==> 3 cached builds.
-- linux-scientific7-x86_64 / gcc@4.8.5 -------------------------
3qoagel gcc@8.2.0  rds64a3 gcc@9.3.0  thfxg6n gcc@12.2.0
$ spack buildcache install -oa /thfxg6n
...
$ spack buildcache list -al hypotcode 
==> 3 cached builds.
-- linux-scientific7-x86_64 / gcc@8.2.0 -------------------------
cf52dd6 hypotcode@3.12.00  twb2xie hypotcode@3.11.08 xnifo6i hypotcode@3.11.07
$ spack buildcache install -oa /xnif06i 
...
$ spack env create hypot_3_11_07
$ spack env activate hypot_3_11_07
$ spack add gcc@12.2.0
$ spack add hypotcode/xnif061
$ spack concretize --reuse
...
$ spack install
...
```
And we have a new spack environment for the v3_11_07 hypotcode.  One could of course add other packages as well to that environment, like emacs text editors or texlive, etc.

### Building packages for distribution

Of course, before packages can be extracted from a build-cache, someone has to build them, and put them into the build-cache.  Because  of details of how Spack relocates binary packages, you want to use a Spack instance with a standard "padding_depth" (we've chosen 255 at Fermilab), so you get binaries that can be relocated anywhere you are likely to put them, as well as install them as dependencies in a build Spack instance.   Then you can build packages suitable for pushing into the build-caches.  So lets say you have such a build instance at /local/build1, and you want to build the new hypotcode release.  You can build an environment, add the specific package dependency versions you want to it, and install the packages, then copy the lot over to the build-cache and reindex it.
This looks something like:
```
$ . /local/build1/setup-env.sh
$ spack env create hypot_v3_12_02
$ spack env activate hypot_v3_12_02
$ spack add boost@1.75
$ spack add catch2@2.13
...
$ spack add art@3.12.01
$ spack add hypotcode@3.12.02
$ spack concretize --reuse
$ spack install
...
$ spack buildcache create -d /scratch/wherever hypotcode@3.12.02
...
$ cd /scratch/wherever
$ scp -r build_cache products@fifeutilgpvm01:/spack_cache/
$ ssh products@fifeutilgpvm01.fnal.gov sh /spack_cache/.mkindex.html
```
Note that rather than do the long sequence of `spack add` commands above, one could also copy the spec.yaml file from a previous such environment, and edit the versions, etc. and then do the concretize and install steps.

### Specialized Spack instances

What if you want to start from the regular experiment package area base, but have a few different packages of your own?