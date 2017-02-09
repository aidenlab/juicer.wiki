The command line tools are very powerful; they include the [feature annotation](Feature-Annotation) algorithms and [APA](APA), as well as [Juicebox Pre](Juicebox-Pre) for creating .hic files and [Dump](Data-Extraction) for extracting data. This quick start guide shows you how to create a .hic file from your own data using the command line tools and how to extract a contact map. Check out the links to the right for more information.

1. Download the [Juicebox command line tools jar](http://hicfiles.s3.amazonaws.com/internal/juicebox_tools/8.5.16/juicebox_tools.7.0.jar)
Also available [here](http://www.aidenlab.org/commandlinetools/).
2. Download the [test data set](data/test.txt.gz)
3. Type 
    `java -jar juicebox_tools.7.0.jar pre data/test.txt.gz data/test.hic hg19`
  The format of the input txt.gz file is explained [here]().
4. A .hic file should be produced. In Juicebox, click File -> Open.. and then
    click the Local button at the bottom of the dialog. Navigate to the data/ 
    directory and click on test.hic
5. The file should load. Click on chromosome 1. Use the resolution slider to 
    go to 1Mb resolution (the resolution between 2.5Mb and 500Kb). 
6. To verify everything worked correctly, move your mouse until it hovers over
    the bin at 100mb x 100mb.
7. The hover text on the right should read:
      ```
      1:100,000,001-101,000,000
      1:100,000,001-101,000,000
      observed value = 410
      expected value = 339.504
      O/E = 1.208
      ```
8. To extract the data matrices from the .hic file, go to the command prompt.
9. Type:
      `java -jar juicebox_tools.7.0.jar dump observed KR data/test.hic 1 1 BP 2500000 chr1.txt`
10. The file chr1.txt contains the observed matrix of chromosome 1 with 
    KR (Balanced) normalization at 2.5Mb resolution.


