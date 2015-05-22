## compile and build

1. In your cloned project, go to _MFIblocks_ folder, open command-line and run `env.bat`.
1. run `mvn clean install` (if some tests fail, run `mvn clean install -DskipTests=true`)
1. by default the JAR artifact is copied to: `.\original\target` and to `env.TMP` which on windows is `C:\Users\YourUser\AppData\Local\Temp`. on Build you can copy it to another location: `mvn clean install -Djar.destination=your\dir\path`
1. Go To `.\original\target` and copy `original-0.0.1.jar` to MFIB folder.
1. Extract `.\original\hyperic-sigar-1.6.4.rar` to `c:\mfib\hyperic-sigar-1.6.4`

## run
Go to `mfib` dir and open command-line.

1. run `java -jar ForkService.jar 7899`
1. run `java -javaagent:classmexer.jar -Djava.library.path=./hyperic-sigar-1.6.4/sigar-bin/lib -cp original-0.0.1.jar fimEntityResolution.BottomUp <PARAM>`

where `<PARAM>` are:
* SPARK or anything else
* path to lexicon.txt
* path to ids.txt
* The set of **min_th** parameters you would like the algorithm to run on.
This is the minimum score each cluster must have. cluster whose score is below this value will be disregarded.
(**This parameter is optional** and 0 can be provided as the only parameter effectively eliminating the threshold). (can be comma separated value) for example: `0,0.05,0.1,0.15,0.2`
* path to matching.txt
* path to NoSW.txt
* path to originalRecordsFile.csv
* **minsup**  - The set of min supports to use. The minimal number of records in a cluster (for example `2`)
* The set of **p** parameters to use as the Neighberhood Growth constraints (can be comma separated)
for example `1.5,2,3,5,10`.
Every cluster must apply to the following rule:
For each record `t` the following must apply `p*minsup >= #records that share any other block with t`. 
* Print format:
`[S,Data/Original.csv] - print blocks with original records from CSV and some statistics.
 [N] - no block printing.
 [B] - print only blocks with records ids`

An example:

`java -javaagent:classmexer.jar -Djava.library.path=./hyperic-sigar-1.6.4/sigar-bin/lib -cp original-0.0.1.jar fimEntityResolution.BottomUp SPARK datasets/lexicon.txt datasets/ids.txt 0,0.05,0.1,0.15,0.2,0.25,0.3,0.35,0.4,0.45,0.5,0.55,0.6,0.65,0.7,0.75,0.8,0.85,0.9,0.95,1 datasets/matching.txt datasets/NoSW.txt <PATH_TO_FILE>/originalRecordsFile.csv 2 1.5,2,3,5,10,20 N`