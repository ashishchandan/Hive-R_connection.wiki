library("rJava")
library("RJDBC")

cp = c("/home/achand006c/hadoop-core-0.20.2.jar","/usr/lib/hive/lib/hive-jdbc.jar", "/usr/lib/hadoop/client/hadoop-common.jar", "/usr/lib/hive/lib/libthrift-0.9.2.jar", "/usr/lib/hive/lib/hive-service.jar", "/usr/lib/hive/lib/httpclient-4.2.5.jar", "/usr/lib/hive/lib/httpcore-4.2.5.jar", "/usr/lib/hive/lib/hive-jdbc-standalone.jar")
.jinit(classpath=cp)

#initialisation de la connexion
drv <- JDBC("org.apache.hive.jdbc.HiveDriver",
            "/usr/hdp/2.2.4.2-2/hive/lib/hive-jdbc-0.14.0.2.2.4.2-2-standalone.jar",
            identifier.quote="`")
conn <- dbConnect(drv, "jdbc:hive2://172.27.30.135:10000", "Username", "Password")


query = "show databases"
hres <- dbGetQuery(conn, query)

esd_attr_to_logical_name_mapping <-dbGetQuery(conn, "select * from new_user.esd_attr_to_logical_name_mapping")

dbGetQuery(conn, "desc new_user.esd_attr_to_logical_name_mapping")


rxImport(inData = esd_attr_to_logical_name_mapping , outFile = "esd_attr_to_logical_name_mapping.xdf",
        overwrite = TRUE)


rxGetInfo(esd_attr_to_logical_name_mapping , getVarInfo = TRUE , n = 10)

rxDataStep(inData = esd_attr_to_logical_name_mapping ,
           outFile = "esd_attr_to_logical_name_mapping.xdf" ,
           overwrite = TRUE, rowSelection = esd_attr_to_logical_name_mapping.table_name == "esd_authorization")


rxSummary(~ esd_attr_to_logical_name_mapping.table_name , data = esd_attr_to_logical_name_mapping)


