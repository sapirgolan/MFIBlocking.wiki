# Generate input for MFIB

## dataset adaptation

In datasets where the true match is known this is signified by an column named "class" which will contain the same value (key) for matching tuples.
This information is used to create a match file (out parameter 3 in the first stage of the algorithm).
Obviously, the actual dataset used by the algorithm does not contain this information and it is disregarded after the match file is created.
In order to imitate a situation in which two sources are integrated and to force the algorithm
to disregard similarities between tuples in the same source, then an attribute names "source" has to appear in the dataset which
will contain the identifier of the source the tuple originated from


## generate input files
At first you have to generate the lexicon file and transform your dataset into a dataset of _q-gram ids_.  
To do so you have to run `java -jar CreateFiles.jar <PARAMS>`  
The value of `<PARAMS>` is:


1. [_Input_] Path to the your dataset in **csv** format.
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