
[Spack](https://spack.readthedocs.io/en/latest/features.html) is an excellent package manager with excellent facilities for building and installing packages.  

However, for building software that is going to run in a Grid environment, encourage use of binary package distribution, and to assist our users who are migrating from UPS packaging, we have several [recommendations](recommendations) and [tools](tools), included in this repository.

Getting Started

The current recommendation is to use our bootstrap script to install spack, for one of our releases:
* make an empty directory where you want to place your spack instance
* cd there
* fetch a release branch of our bootstrap script with wget or curl, one of
    * [v2.19.0.fermi](https://github.com/FNALssi/spack-infrastructure/raw/v2.19.0_release/bin/bootstrap)
    * [v2_17_01](https://github.com/FNALssi/spack-infrastructure/raw/v2_17_01_fix/bin/bootstrap)
    * [v_17_01_hotfix](https://github.com/FNALssi/spack-infrastructure/raw/v2_17_01_hotfixes/bin/bootstrap)
* run "bootstrap.sh" 
* Get a cup of coffee or your favorite beverage
* source setup-env.sh 

