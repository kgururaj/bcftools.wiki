## Compiling
You need a relatively new compiler. I have been testing it with gcc-4.9.1.

You need SQLite3 headers to compile bcftools. In CentOS-6, this is a package called sqlite-devel.

    yum provides *include/sqlite3.h

Dependency: [htslib](https://github.com/kgururaj/htslib)

    git clone https://github.com/kgururaj/htslib
    cd htslib
    git checkout intel_fixes

Checkout the correct branch of bcftools:

    git clone https://github.com/kgururaj/bcftools
    cd bcftools
    git checkout intel_fixes

Your directory structure (under directory _dir_) should look like this:

    shell: cd dir
    shell: ls
    htslib/
    bcftools/
    shell: cd bcftools
    shell: make -j 8

## Prep work
You should have the SQLite file setup with the tables created. Make sure that the SQLite file is located on a local hard drive (and not on a shared filesystem like NFS/Lustre etc since file locking does not always work well on those file-systems).

    sqlite3 samples_and_fields.sqlite
    sqlite>CREATE TABLE contig_names ( contig_name VARCHAR(250) UNIQUE on conflict fail, contig_idx INTEGER PRIMARY KEY, contig_length bigint, contig_offset bigint UNIQUE on conflict fail);
    sqlite>CREATE TABLE field_names ( field_name VARCHAR(250) UNIQUE on conflict fail, field_idx INTEGER PRIMARY KEY);
    sqlite>CREATE TABLE sample_names ( sample_name VARCHAR(250) UNIQUE on conflict fail, sample_idx INTEGER PRIMARY KEY);

## Running

    ./bcftools view -O t --sqlite=samples_and_fields.sqlite --tiledb-output-format=csv_v1  \
        [--tiledb-treat-deletions-as-intervals] \
        -o test_outputs/t0.csv test_inputs/t0.vcf
* -O t : output file for TileDB
* --sqlite=samples_and_fields.sqlite : Path to SQLite file
* --tiledb-output-format=csv_v1 : Output CSV in a format compatible with newest version of TileDB. Other options include _v0_, _bin\_v1_. However, _bin\_v1_ has not been tested yet.
* --treat-deletions-as-intervals : Deletions are treated as intervals, i.e, they have an END value greater than the begin position. The length of the interval is equal to the length of the reference in the VCF record.
* -o test.csv : Output file name. If this option is not provided, write to stdout.

The tool can accept vcf, bcf and zipped files (decompressed on the fly) as input.

## Controlling the output

### Sample name
By default, bcftools gets the sample name from the VCF header. See the last line of the header (just before the variants start) - you should see something similar to:

    #CHROM  POS     ID      REF     ALT     QUAL    FILTER  INFO    FORMAT  HG00141

The last fields after FORMAT show the sample names in the VCF file. However, since the Broad team wants to name its samples differently, I provide a command line argument to override the sample name. For example:

    ./bcftools view -O t --sqlite=samples_and_fields.sqlite --tiledb-output-format=csv_v1  \
        -o test_outputs/t0.csv --tiledb-override-sample-name=HG01530 test_inputs/t0.vcf

Note that to use this override, the input VCF must have EXACTLY ONE sample - multiple samples per VCF are NOT allowed with the override argument.

### Consistent SQLite samples numbering across nodes
SQLite does not work at all in multi-node systems. So, the recommended way is to update the SQLite tables sequentially per node and then copy the final file to all nodes.

    ./bcftools view -O t --sqlite=samples_and_fields.sqlite --tiledb-output-format=csv_v1  \
        --header-only --tiledb-override-sample-name=HG01530 test_inputs/t0.vcf

Run the above command for every VCF file sequentially - only the header will be accessed and the SQLite tables will be updated, if necessary. Once you have run this on all samples (across multiple nodes), synchronize the final SQLite file among all nodes. From then on, the SQLite file is never updated.

### Inserting anchor cells into the CSV file
To limit the number of cells scanned by the left sweep operation within a TileDB query, anchor cells need to be inserted into the array. One quick way of inserting anchor cells is to produce CSV files with anchor cells. Anchor cells have the following characteristics:
* Correct co-ordinates - row and column idx
* END value set to -1
* All other fields are NULL/empty

To control the number of anchor cells inserted, use the parameter --tiledb-anchor-interval=\<integer\>. Smaller this value, greater the number of anchor cells inserted.

For the 1000genome VCFs, using 100K for the value of the anchor interval adds an overhead of around 1.2%. Using 10K, the overhead is around 17%.

### Diffing two VCF/BCF files
    ./bcftools diff -t <threshold> <gold.vcf> <test.vcf>
The threshold implies that 2 floating point values are considered equal if:

    (relative_error < th || absolute_error < th)

With a threshold of 0.01, the diff succeeds when comparing against the VCF produced by GATK's CombineGVCFS program.

Note that the tool assumes that the chromosome ordering in the two files is the same. If not, it will produce a whole bunch of diff messages (even though the files may be identical in all other respects).