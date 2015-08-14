Welcome to the bcftools wiki!

## Compiling
You need a relatively new compiler. I have been testing it with gcc-4.9.1.

Dependency: [htslib](https://github.com/kgururaj/htslib)

    git clone https://github.com/kgururaj/htslib
    git checkout intel_fixes

Checkout the correct branch of bcftools:

    git clone https://github.com/kgururaj/bcftools
    git checkout intel_fixes

Your directory structure (under directory _dir_) should look like this:

    cd dir
    ls
    htslib/
    bcftools/
    cd bcftools
    make -j 8

