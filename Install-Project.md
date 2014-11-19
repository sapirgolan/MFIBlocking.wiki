# Installation

## Clone the project
1. **Clone** the code - in Git bash run the following command:
`git clone https://github.com/sapirgolan/MFIBlocking.git <folder-name-to-clone>`.

## Maven
1. Download and extract [maven](http://maven.apache.org/download.cgi) into `c:` drive.
1. Install maven plugin for Eclipse, <http://www.eclipse.org/m2e/download/>.

## External Jars
1. In your cloned project, go to _MFIblocks_ folder, open command-line and run **env.bat**.
Run the following command in the command-line.   

* `mvn install:install-file -Dfile=./original/src/main/resources/Classmexer/classmexer.jar -DgroupId=com.javamex -DartifactId=Classmexer -Dversion=0.03 -Dpackaging=jar`

* `mvn install:install-file -Dfile=./original/src/main/resources/sbs/SBS.jar -DgroupId=org.enerj.core -DartifactId=SBS -Dversion=0.0.1 -Dpackaging=jar`

* `mvn install:install-file -Dfile=./original/src/main/resources/simmetrics/simmetrics.jar -DgroupId=uk.ac.shef.wit -DartifactId=simmetrics -Dversion=1.6.2 -Dpackaging=jar`.