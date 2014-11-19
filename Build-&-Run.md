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
*
*
*