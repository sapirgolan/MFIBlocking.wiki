# Generate input for MFIB

## dataset adaptation

### mark the true matches
1. Add a column named `class` which will contain the same value **for all matching tuples** in the dataset.
1. The value can be what ever you want.

This information is used to create a match file (3'd out parameter in create input algorithm).
(Obviously, the actual dataset used by the MFIB does not contain this information and it is disregarded after the match file is created)

### identify different sources
In order to imitate a situation in which two sources are integrated and to force MFIB
to disregard similarities between tuples in the same source, do as followed:

1. Add an attribute names `source` to the dataset.
1. For each record, it need to contain the identifier of the source the record originated from.
1. if you have `N` sources, use `1...N` as identifiers.

## mfib dir
1. Create a folder for MFIB runs ( lets assume it is `c:\mfib` ).
2. download the content <https://www.dropbox.com/sh/fqxv0krr06jpths/AABHTQuDacsG1z1-SVaCa8hGa?dl=0> to it.

## generate input files
At first you have to generate the lexicon file and transform your dataset into a dataset of _q-gram ids_.  
To do so you have to run `java -jar CreateFiles.jar <PARAMS>`  (the jar is placed in `c:\mfib`)

The value of `<PARAMS>` is:


1. * [_Input_] Path to the your dataset in **csv** format.
   * **Due to a bug** please make sure to duplicate the first column that contain any relevant data.
   * Make sure that their is a key,value pair of dataset name and his fields in `\searchEngine\src\main\resources\fieldsName.properties`.
1. [_Output_] Path to where the item ids dataset will be created.
1. [_Output_] Path to the generated matching file which will contain a line per cluster of matching tuples.
1. [_Input_] A properties files specifying certain information about the attributes in the dataset. (As an example see file DS_weights.properties).
1. [Input] A file containing a list of stopwords which will be ignored by the algorithm. (As an example see file stopwords.txt).
1. [_Output_] the output lexicon file used by the algorithm.
1. [_Output_] for debugging purposes, an output file containing the actual items (q-grams).
1. [_Input_] the q-gram size used: 3,4, etc...
1. [_Input_] The dataset size (number of records)
1. [_Input_] The percentege of most frequent items to prune.

An example of this execution:  
`java -jar CreateFiles.jar .\datasets\myData.csv .\datasets\ids.txt .\datasets\matching.txt DS_weights.properties stopwords.txt .\datasets\lexicon.txt .\datasets\NoSW.txt 3 843 0.0`