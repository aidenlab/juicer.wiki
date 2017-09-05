<img src="https://github.com/theaidenlab/juicer/wiki/images/data_extraction.png" width="100%" alt="Data Extraction">

The Juicebox tools command *dump* is used to extract data from .hic files. The .hic files can be local or stored on a web-accessible server.  Please see [the examples](#examples) below for how to extract data (**without downloading!**) from the Hi-C archive.  The web addresses for the files are listed on [our data page](http://aidenlab.org/data.html).  You can also find them by looking at [the Juicebox properties file](https://github.com/theaidenlab/juicebox/wiki/Loading-Maps-(the-File-menu)#changing-the-menu).

For programmatic access to .hic files, please see [straw, our fast data extraction software](https://github.com/theaidenlab/straw/wiki)

# Usage #
```
Usage:   
juicebox dump <observed/oe> <NONE/VC/VC_SQRT/KR> <hicFile(s)> <chr1>[:x1:x2] <chr2>[:y1:y2] <BP/FRAG> <binsize> [outfile]
         dump <norm/expected> <NONE/VC/VC_SQRT/KR> <hicFile(s)> <chr> <BP/FRAG> <binsize> [outfile]
         dump <loops/domains> <hicFile URL> [outfile]
```
The “dump” command for matrices takes 8 arguments and produces text in sparse matrix format
(row, column, value). Hi-C matrices are symmetric. Here are the arguments:
* The kind of matrix you would like to dump. Must be one of observed/oe.   
* The kind of normalization you want to apply. Must be one of 
NONE/VC/VC_SQRT/KR. VC is vanilla coverage, VC_SQRT is square root of vanilla 
coverage, and KR is Knight-Ruiz or Balanced normalization.
* The .hic file or files you want to extract data from. If you list multiple files, the matrices will be summed together then dumped
* chr1: The first chromosome. Optional: x1:x2 gives the range to dump on chr1
* chr2: The second chromosome. Optional: y1:y2 gives the range to dump on chr2
* The unit of resolution, BP/FRAG. BP is base-pair delimited resolution and 
FRAG is fragment delimited.
* The bin size. By default, for BP, this is one of <2500000, 1000000, 500000, 250000,
100000, 50000, 25000, 10000, 5000> and for FRAG this must be one of <500, 200, 100, 50, 20, 5, 2, 1>
* The output file, optional

There are two optional boolean flags, `-v` for verbose mode and `-d` for producing a dense matrix.

For vectors, the arguments are mostly the same.  Only one chromosome is allowed (since normalization vectors are calculated intrachromosomally).  

For loops and domains, dump works from a given URL and simply looks for and dumps the domain and loop files associated with that URL.

# Examples #
```
java -jar juicer_tools.jar dump observed KR https://hicfiles.s3.amazonaws.com/hiseq/gm12878/in-situ/combined.hic 1:20480000:40960000 1:20480000:40960000 BP 10000 combined_10Kb.txt
```
This will dump the observed matrix of chromosome 1 from 20.48MB to 40.96MB with KR normalization at 10000 BP resolution. The file used is the GM12878 in-situ combined map from [Rao & Huntley, et al. 2014](http://www.cell.com/cell/abstract/S0092-8674(14)01497-4).

```
java -jar juicer_tools.jar dump norm VC filename.hic X BP 5000 chrX_norm.txt
```
This will dump the VC normalization vector of chromosome X at 5Kb resolution to
the file chrX_norm.txt

```
java -jar juicer_tools.jar dump oe NONE filename.hic 2 2 FRAG 10 chr2_oe.txt
```
This will dump the O/E matrix with no normalization of chromosome 2 at 10f 
resolution.

```
java -jar juicer_tools.jar dump observed VC_SQRT filename.hic 1 5 BP 100000 chr1_chr5.txt
```

This will dump the observed interchromosomal matrix of chromosome 1 vs 
chromosome 5 with square root VC normalization at 100Kb resolution to the file 
chr1_chr5.txt.

```
java -jar juicer_tools.jar dump domains https://hicfiles.s3.amazonaws.com/hiseq/gm12878/in-situ/combined.hic domains.txt
```

This will dump the domains associated with the Cell 2014 in-situ combined map to the file domains.txt