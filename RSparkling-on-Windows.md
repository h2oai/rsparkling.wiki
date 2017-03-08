# RSparkling in Windows - Trouble Shooting

This page is used to provide tips for trouble shooting when using RSparkling on Windows.

The RSparkling R package is an extension package for
[SparklyR](http://spark.rstudio.com)
that creates an R front-end for the [Sparkling Water](https://mvnrepository.com/search?q=h2o+sparkling+water)
Spark package from
[H2O](http://h2o.ai).
This provides an interface to H2O's high performance, distributed machine learning algorithms on Spark, using R.

This package implements basic functionality (creating an H2OContext, showing the H2O Flow interface, and converting between Spark DataFrames and H2O Frames).  The main purpose of this package is to provide a connector between SparklyR and H2O's machine learning algorithms. 


## Getting Started on Windows

###	Download and Configure Spark and Sparkling Water
1. Download [Sparkling Water](http://www.h2o.ai/download/)
2. Download [Spark](https://spark.apache.org/downloads.html)
3. Unzip Sparkling Water and Spark files
4. Set `SPARK_HOME` environment variables to the location of the downloaded Spark folder
5. Set `HADOOP_HOME` to `%SPARK_HOME%/tmp/hadoop`
6. Set the `spark.sql.warehouse.dir` property in your Spark configuration file.
	+	Note: This needs to be done in the conf file not in R
	+	In your Spark configuration file add the following line: `spark.sql.warehouse.dir  file:///tmp/spark-warehouse`
	+	If you need to create a Spark configuration file, you can do this by copying the `spark-defaults.conf.template` in the `$SPARK_HOME/conf/` folder and saving the copied version as `spark-defaults.conf`.

###	Install R packages
1.	Start R.
2. Install sparklyr: `install.packages(sparklyr)`
3. Install rsparkling: `install.packages(rsparkling)`
4. Install h2o for R

```
# The following two commands remove any previously installed H2O packages for R.
if ("package:h2o" %in% search()) { detach("package:h2o", unload=TRUE) }
if ("h2o" %in% rownames(installed.packages())) { remove.packages("h2o") }

# Next, we download packages that H2O depends on.
pkgs <- c("methods","statmod","stats","graphics","RCurl","jsonlite","tools","utils")
for (pkg in pkgs) {
    if (! (pkg %in% rownames(installed.packages()))) { install.packages(pkg) }
}

# Now we download, install, and initialize the H2O package for R. 
# In this case we are using rel-tverberg 2 (3.10.3.2).
install.packages("h2o", type = "source", repos = "http://h2o-release.s3.amazonaws.com/h2o/rel-tverberg/2/R")
```

## Testing Script
Use the following script below to test if you have any RSparkling issues.  The script will check that you can: 1.) connect to Spark, 2.) start h2o, and 3.) copy a R dataframe from R to a Spark DataFrame.

```
library(sparklyr)
options(rsparkling.sparklingwater.version = "2.0.1") # Using Sparkling Water 2.0.1
library(rsparkling) 

# Set spark connection
sc <- spark_connect(master = "local", version = "2.0.0")

# Create H2O Context
h2o_context(sc)

# Copy R dataset to Spark
library(dplyr)
mtcars_tbl <- copy_to(sc, mtcars, overwrite = TRUE)
mtcars_tbl
```

## Trouble Shooting

### Error from running `spark_connect`

```
Error in force(code) :
  Failed while connecting to sparklyr to port (8880) for sessionid (4388): Gateway in port (8880) did not respond.
  ....
  :: problems summary ::
:::: WARNINGS
               [NOT FOUND  ] commons-io#commons-io;2.4!commons-io.jar (16ms)
 
        ==== local-m2-cache: tried
```
 
This may be caused by the Windows Firewall.  The package RSparklyR is downloading jars from Maven Center repository to run the `spark_connect` function.  This issue is due to Windows Firewall which actively prevents `Java.exe` from reaching out to the internet and downloading.

To fix this error, download the files manually from the Maven repository.
 
 
### Error from running `h2o_context`

```
 Error: org.apache.spark.SparkException: Job aborted due to stage failure: Task 3 in stage 2.0 failed 1 times, most recent failure: Lost task 3.0 in stage 2.0 (TID 13, localhost): java.lang.NullPointerException
        at java.lang.ProcessBuilder.start(ProcessBuilder.java:1012)
        at org.apache.hadoop.util.Shell.runCommand(Shell.java:483)
        at org.apache.hadoop.util.Shell.run(Shell.java:456)
        at org.apache.hadoop.util.Shell$ShellCommandExecutor.execute(Shell.java:722)
        at org.apache.hadoop.fs.FileUtil.chmod(FileUtil.java:873)
        at org.apache.hadoop.fs.FileUtil.chmod(FileUtil.java:853)
        at org.apache.spark.util.Utils$.fetchFile(Utils.scala:471)
```

This is caused because `HADOOP_HOME` environment variable is not explicitly set. Set to `the HADOOP_HOME` environment to `%SPARK_HOME%/tmp/hadoop`.


### Error from running `copy_to`

```
Error: java.lang.reflect.InvocationTargetException
        at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
        at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
        at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
        at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
        at org.apache.spark.sql.hive.client.IsolatedClientLoader.createClient(IsolatedClientLoader.scala:258)
        at org.apache.spark.sql.hive.HiveUtils$.newClientForMetadata(HiveUtils.scala:359)
        at org.apache.spark.sql.hive.HiveUtils$.newClientForMetadata(HiveUtils.scala:263)
        at org.apache.spark.sql.hive.HiveSharedState.metadataHive$lzycompute(HiveSharedState.scala:39)
```

This is caused because there are no permissions to the folder: `file:///tmp/hive`.  You can run a command in the command prompt which will change the permissions of the `/tmp/hive` directory.  It will change the permissions of the `/tmp/hive` directory so that all three users (Owner, Group, and Public) can Read, Write, and Execute.  

In order to change the permissions you can do the following: 

Go to the command prompt and write: 

`\path\to\winutils\Winutils.exe chmod 777 \tmp\hive`

## References

* [Main documentation site for RSparkling](https://github.com/h2oai/rsparkling)
* [H2O.ai website](http://h2o.ai)
* Code for the example shown below is [here](https://github.com/h2oai/rsparkling/blob/master/README.md).
