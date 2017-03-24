# How can I access published Hi-C data?
You can use Juicebox and Juicer command line tools directly on URLs. Check out [our data page](http://aidenlab.org/data.html) for those links. We recommend this method as opposed to downloading full .hic files, but if there's an experiment you plan to explore a lot and/or you have a bad internet connection, you can download locally.

If you would like to download a local version of a .hic file, check out the GEO repository for the experiment. We have also put some maps up in a [Box mirror](https://bcm.app.box.com/v/aidenlab)

You can also parse the default properties file at http://hicfiles.tc4ga.com/juicebox.properties to grab the web address of the file you're interested in.

# How do I create my own .hic files from my own data?
Check out the Juicer command line tools [pre command](https://github.com/theaidenlab/juicer/wiki/Pre)

# What's the format of the restriction site file?
See [these directions](https://github.com/theaidenlab/juicer/wiki/Pre#restriction-site-file-format)

# Error: the chromosome combination appears in multiple blocks
Please see [this thread](http://www.aidenlab.org/forum.html?place=msg%2F3d-genomics%2F2w1OGHo5XdM%2FcIiHCuP_AQAJ)

# Juicer (pre) is slow and/or takes a lot of memory
Try running without a fragment map.  For the Juicer pipeline, use the flag `-x` to exclude fragment maps. At the [Pre](https://github.com/theaidenlab/juicer/wiki/Pre) stage, simply don't send in the restriction site file.

If you are only interested in a few resolutions, you can call Pre with the `-r` flag.  E.g., to create a file with only 25Kb and 10Kb binned maps, do `-r 5000,10000`

# I have already binned and/or normalized data, how do I create a .hic file?
Use [Pre](https://github.com/theaidenlab/juicer/wiki/Pre) with the nine column "score" format.  See https://github.com/theaidenlab/juicer/wiki/Pre#short-with-score-format

# My question wasn't answered here
Please search the [3D genomics forum](http://aidenlab.org/forum.html) and ask your question there
