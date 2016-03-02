Sys.setenv(HIVE_HOME="/usr/hdp/2.2.6.4-1/hive") 
Sys.setenv(HADOOP_HOME="/usr/hdp/2.2.6.4-1/hadoop") 
rhive.env(ALL=TRUE) 
rhive.init() 
rhive.connect("ebdp-ch2-e001d.sys.comcast.net/   IP",user="ccv", password="pwd")


rhive.query("show databases")