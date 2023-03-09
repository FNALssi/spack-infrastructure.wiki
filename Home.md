
[Spack](https://spack.readthedocs.io/en/latest/features.html) is an excellent package manager with excellent facilities for building and installing packages.  

However, for building software that is going to run in a Grid environment, encourage use of binary package distribution, and to assist our users who are migrating from UPS packaging, we have several [recommendations](recommendations) and [tools](tools), included in this repository.

Getting Started

The current recommendation is to use our bootstrap script to install spack, for one of our releases:
* make an empty directory where you want to place your spack instance
* cd there
* fetch a release branch of our bootstrap script with wget or curl, one of
    * [v2.19.0_release](https://github.com/FNALssi/spack-infrastructure/raw/v2.19.0_release/bin/bootstrap)
    * [v2_17_01](https://github.com/FNALssi/spack-infrastructure/raw/v2_17_01_fix/bin/bootstrap)
    * [v2_17_01_hotfix](https://github.com/FNALssi/spack-infrastructure/raw/v2_17_01_hotfixes/bin/bootstrap)
* run "bootstrap.sh" 
* Get a cup of coffee or your favorite beverage
* source setup-env.sh 

Sample session:
```
   $ wget https://github.com/FNALssi/spack-infrastructure/raw/v2.19.0_release/bin/bootstrap
   $ bash ./bootstrap
   Putting detail log in /tmp/bootstrap32512.log
   Cloning FNALssi spack-infrastructure repository          
   Setting up spack         
   Finding compilers           
   $ source setup-env.sh
   $ spack find
   -- linux-scientific7-x86_64 / gcc@4.8.5 -------------------------
   patchelf@0.13.1

   -- linux-scientific7-x86_64_v2 / gcc@4.8.5 ----------------------
   spack-infrastructure@v2.19.00
    ==> 2 installed packages

   $ spack buildcache list -al gcc
   ==> 3 cached builds.
   -- linux-scientific7-x86_64 / gcc@4.8.5 -------------------------
   3qoagel gcc@8.2.0  rds64a3 gcc@9.3.0  thfxg6n gcc@12.2.0

   $ spack buildcache install -oa /thfxg6n 
   ...

```

