#Database Initialisation 
Open an SQL client and launch the 3 provided sql scripts
* ora_tables X.X.X.sql
* init_first_only X.X.X.sql

#Application deployment
##Webapp deployment 
Copy the dgm.war file into the [...]\tomcat\webapps directory. Don't forget to delete the DGM folder & DGM.war file first to clear the cache.
##Parameters
Create a new directory in your system (in my environment C:/dgm) and change the parameter into the context.xml to add the datasource and other parameters	
* Take a look on the context.xml into the war file to be inspired ;-)
* Otherwise, Modify the context.xml file to match your DB connection and parameters like this
Add the new DataSource into the <context> tags like that :

> &lt;Resource name="jdbc/GOVERNANCE" auth="Container"
> type="javax.sql.DataSource"
> driverClassName="oracle.jdbc.driver.OracleDriver"
> url="jdbc:oracle:thin:@localhost:1521:orcl"
> username="DGM" password="DGM" maxActive="100" />

Add this entry :	
> &lt;Parameter name="joy-appdir" value="C:/dgm" override="true"/>

Then ... Restart the tomcat server !

#Finally
After that you will have to 
* Check the application parameters
* Initialize the datamart (by importing the data through Informatica Data Quality if you have it or by directly copying your data into the landing tables).

That should work :-)