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

## Prep work
You should have the sqlite file setup with the tables created

    sqlite3 samples_and_fields.sqlite
    sqlite>CREATE TABLE contig_names ( contig_name VARCHAR(250) UNIQUE on conflict fail, contig_idx INTEGER PRIMARY KEY, contig_length bigint, contig_offset bigint UNIQUE on conflict fail);
    sqlite>CREATE TABLE field_names ( field_name VARCHAR(250) UNIQUE on conflict fail, field_idx INTEGER PRIMARY KEY);
    sqlite>CREATE TABLE sample_names ( sample_name VARCHAR(250) UNIQUE on conflict fail, sample_idx INTEGER PRIMARY KEY);

## Running

    ./bcftools view -O t --sqlite=samples_and_fields.sqlite --tiledb-output-format=csv_v1  --tiledb-override-sample-name=HG01530 -o test_outputs/t0.csv test_inputs/t0.vcf
* -O t : output file for TileDB
* --tiledb-output-format=csv_v1 : Output CSV in a format compatible with newest version of TileDB. Other options include _v0_, _bin\_v1_. However, _bin\_v1_ has not been tested yet.