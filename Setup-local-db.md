http://hsqldb.org/

cd ~/hsqldb-2.5.0/hsqldb/lib/

java -cp hsqldb.jar org.hsqldb.server.Server --database.0 file:mydb --dbname.0 xdb

java -cp hsqldb.jar org.hsqldb.util.DatabaseManagerSwing