Juicer is designed to be run on a cluster system. We have created versions of
Juicer that run on [Univa](https://github.com/theaidenlab/juicer/tree/master/UGER), [SLURM](https://github.com/theaidenlab/juicer/tree/master/SLURM), and 
[LSF](https://github.com/theaidenlab/juicer/tree/master/LSF). If you'd like to run in the cloud, please see our [AWS](Running-Juicer-on-Amazon-Web-Services) directions to get started. 

The below directions apply to all systems, including the [single node](https://github.com/theaidenlab/juicer/tree/master/CPU) version.

# Juicer Quick Start #
1. Choose your cluster system or single CPU. Juicer is currently available in the cloud on [AWS](Running-Juicer-on-Amazon-Web-Services), on [LSF](https://github.com/theaidenlab/juicer/tree/master/LSF), [Univa](https://github.com/theaidenlab/juicer/tree/master/UGER), or [SLURM](https://github.com/theaidenlab/juicer/tree/master/SLURM), or on a single [CPU](https://github.com/theaidenlab/juicer/tree/master/CPU)
2. Follow the instructions in the [Installation](Installation) section.  Be sure you know how to load the required software on your system; cluster systems might have slightly different names.
3. Log into your cluster
4. Install the appropriate Juicer scripts for your system in a directory; we will assume this directory is `/home/user/juicedir`
5. Under `/home/user/juicedir`, there should be a folder `references` that contains the reference fasta file for your genome
and the BWA index files. You can soft-link if necessary, or otherwise download the fasta files from [UCSC](http://genome.ucsc.edu/) and run `bwa index` on the fasta file.
6. Under `/home/user/juicedir`, you should also create a folder `restriction_sites`. This should contain your [restriction site file](File-formats). You can create this file using the [generate_site_positions.py](https://github.com/theaidenlab/juicer/blob/master/misc/generate_site_positions.py) Python script, or download already created ones from [the Juicer AWS mirror](https://bcm.box.com/v/juicerawsmirror). 
7. [Optional, only for deep maps] Create the bedfile folder
8. Create a custom directory (e.g. mkdir -p /custom/filepath/MyHIC)
9. Download the test data.
   * Option 1: To see how Juicer runs on a deep sequencing test data set, download the following, consisting of chromosome19 from the Cell 2014 in-situ combined GM12878 map: 
      * [chr19_R1.fastq.gz](http://juicerawsmirror.s3.amazonaws.com/opt/juicer/work/MBR19/fastq/chr19_R1.fastq.gz) 
      * [chr19_R2.fastq.gz](http://juicerawsmirror.s3.amazonaws.com/opt/juicer/work/MBR19/fastq/chr19_R1.fastq.gz)
   * Option 2: To run Juicer on a small test data set, download the following MiSeq GM12878 in-situ files:
      * [HIC003_R1.fastq.gz](http://juicerawsmirror.s3.amazonaws.com/opt/juicer/work/HIC003/fastq/HIC003_S2_L001_R1_001.fastq.gz) 
      * [HIC003_R2.fastq.gz](http://juicerawsmirror.s3.amazonaws.com/opt/juicer/work/HIC003/fastq/HIC003_S2_L001_R2_001.fastq.gz)

    Create a fastq directory under the top directory (e.g.  `cd /custom/filepath/MyHIC; mkdir fastq`)
10. Soft-link or copy your fastq files (zipped or unzipped) to that directory
11. Type `screen` then launch Juicer:
    ```
    /local/path/scripts/juicer.sh [options]
    ```
    where /local/path refers to the folder containing the scripts folder bundling the necessary files included with this distribution. The most important options are `-g <genomeID>` and `-s <restriction_site>`. The files will be split if necessary and Juicer will launch.  See [Usage](Usage) for more options.
12. Check out the results with the appropriate command in your cluster; `bjobs` for LSF and AWS, `squeue` for SLURM, `qstat` for Univa. The single CPU script will run until it finishes or exits.
13. If there are no jobs left, type `cat debug/finalcheck*`; you should see a "Pipeline successfully completed" message. For some clusters, there might be only one file, e.g. `lsf.out` or `uger.out`; in this case, type `tail lsf.out` to see the message.
14. Results are available in the aligned directory. The Hi-C maps are in inter.hic (for MAPQ > 0) and inter_30.hic (for MAPQ >= 30). The Hi-C maps can be loaded in [Juicebox](https://github.com/theaidenlab/juicebox/wiki) and explored. They can also be used for [feature annotation and analysis](Feature-Annotation) and to [extract matrices](Data-Extraction) at specific resolutions. You can also directly manipulate them with the [Straw API](https://github.com/theaidenlab/straw/wiki)
15. These results also include automatic feature annotation. The output files include a genome-wide annotation of loops and, whenever possible, the CTCF motifs that anchor them (identified using the [HiCCUPS](HiCCUPS) algorithm). The files also include a genome-wide annotation of contact domains (identified using the [Arrowhead](Arrowhead) algorithm). The formats of these files are described in the [Juicebox](https://github.com/theaidenlab/juicebox/wiki/Annotations) tutorial online; both files can be loaded into Juicebox as a 2D annotation.
16.  To download a file (e.g. inter.hic) from AWS to load into Juicebox, type:
```
  sftp -i Juicer_AWS.pem ubuntu@<given IP address>  
  cd /custom/filepath/MyHIC 
  get inter.hic  
  get inter_30.hic  
  get ... (each of hiccups, apa, motifs, and arrowhead output files)  
```