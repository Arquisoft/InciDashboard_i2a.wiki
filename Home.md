Welcome to the InciDashboard_i2a wiki!

The incidence dashboard will be used by the incident management staff, and can visualize and manage the incidents that appear in the system. 
The incidents are shown in a map, according to their location and are clustered if they are close to each other.
Each operator can see the incidents that have been assigned, and can manage them.

The incidents are reported by the InciManagement program, which sends them via a Kafka server if they meet some specific requirements. These Kafka messages are continuously being listened by the InciDashboard and shown in the web application.

### Contributors
* Jesús Atorrasagasti
* Juan Aza
* Lorena Castillero

### Prepare files for running process
In order to run the application in batch format we should first generate the .jar file needed in the running process. This will all be done by typing the following command while been located in the folder where we have the pom.xml file.

```
cd (location of pom.xml)
mvn package
```
The next process is to move the generated .jar file one level up from the target folder with the following command.

#### In Windows
```
cd target
move .jar ../
cd ..
```

#### In Linux
```
cd target
mv .jar ../
cd ..
```

### Running the application

Run the following command in the cmd in order to execute the program..
```
java -jar .jar
```
To access the application interface you shall access to localhost:8082 in your web browser.


