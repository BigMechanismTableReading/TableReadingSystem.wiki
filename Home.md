#Welcome to the TableReadingSystem wiki!

**NOTE: NEED TO BE UPDATED**

##Eclipse:
###To compile:
If "Download Zip" from github:  
1. Make sure to have M2Eclipse, >=JDK1.7 installed  
2. Import -> Existing Projects into Workspace (can use zip file)
3. Right click on the project -> Maven -> Update Project

###To run:  
The MasterExtractor class has two inputs depending on two run configurations:  
1. PMCIDs file - Asks for a single file listing the PMC ids to run the system on  
2. PMCID - Asks for a single PMCID to run the system on  

####In Eclipse:
1. Right click on Master Extractor -> Run As... -> Run Configurations  
2. Arguments: "(filename)" (1 or 2 depending on configuration) 

####As jar:
1. Package project as a jar   
2. `java ([optional but may be necessary] -Xmx16384m) -jar (jarname)`
3. The application will wait for you to enter a 1 (list of PMCS) or 2 (single PMC file), then the path to file

##To compile and run Command Line:   
1. `git clone https://github.com/BigMechanismTableReading/TableReadingSystem.git`  
2. `mvn clean compile assembly:single`   
3. `java ([optional but may be necessary] -Xmx16384m) -jar BigMechanismTableReader-0.0.1-jar.with-dependencies.jar "(filename)" (1 or 2 depending on configuration)`

