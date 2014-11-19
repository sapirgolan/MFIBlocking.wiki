## mfib dir
1. Create a folder for MFIB runs ( lets assume it is `c:\mfib` ).
2. download the content <https://www.dropbox.com/sh/fqxv0krr06jpths/AABHTQuDacsG1z1-SVaCa8hGa?dl=0> to it.

## compile and build

1. In your cloned project, go to _MFIblocks_ folder, open command-line and run `env.bat`.
1. run `mvn clean install` (if some tests fail, run `mvn clean install -DskipTests=true`)
1. Go To `.\original\target` and copy `original-0.0.1.jar` to MFIB folder.
1. Extract `.\original\hyperic-sigar-1.6.4.rar` to `c:\mfib\hyperic-sigar-1.6.4`

## run
Go to `original` folder and open command-line.

1. run `java -jar ForkService.jar 7899`
1. run `java -javaagent:classmexer.jar -Djava.library.path=./hyperic-sigar-1.6.4/sigar-bin/lib -Xmx4g -jar original-0.0.1.jar <PARAM>`

where `<PARAM>` are:
* SPARK or anything else
* path to lexicon.txt
* path to ids.txt
* The set of min_th parameters you would like the algorithm to run on (This parameter is optional and 0 can be provided as the only parameter effectively eliminating the threshold). (can be comma separated value) for example: `0,0.05,0.1,0.15,0.2`
* path to matching.txt
* path to NoSW.txt
* The set of min supports to use (for example `2`)
* MFI
* The set of p parameters to use as the Neighberhood Growth constraints (can be comma separated)
for example `1.5,2,3,5,10`

An example:
`java -javaagent:classmexer.jar -Djava.library.path=./hyperic-sigar-1.6.4/sigar-bin/lib -Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005 -Xmx4g -jar original-0.0.1.jar SPARK datasets/lexicon.txt datasets/ids.txt 0,0.05,0.1,0.15,0.2,0.25,0.3,0.35,0.4,0.45,0.5,0.55,0.6,0.65,0.7,0.75,0.8,0.85,0.9,0.95,1 datasets/matching.txt datasets/NoSW.txt 2 MFI 1.5,2,3,5,10,20`