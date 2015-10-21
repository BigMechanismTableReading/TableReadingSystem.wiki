###To run:  
  To run the full system requires the following directories at the top level:
  * files, fries, tables, papers and index_cards   
  The following files at the top level:  
  * pom.xml, drugsuffixes.txt, 
  * ipi.HUMAN.xrefs, names.tsv, uniprot-taxonomy%3A-Mammalia+%5B40674%5D-.tab, yeast.tab.


TableReader requires two inputs:  
  1. The filename (and path) of a file with a list of PMCIDs to use as input (the corresponding files must be in the root directory of the project)  
  2. A number:  
`0`: full Creates the tables from the original files, determines relevance 
 	then extracts information and writes to index cards  
`1`: partial Uses already made protobufs and determines relevance 
 	then extracts information and writes to index cards  
`2`: HTML partial For HTML Tables only Uses already made protobufs and determines 
 	relevance then extracts information and writes to index cards   
`3`: Excel partial For Excel Tables only Uses already made protobufs and 
 	determines relevance then extracts information and writes to index cards



##To compile and run Command Line:   
1. `git clone https://github.com/BigMechanismTableReading/TableReadingSystem.git`  
2. `mvn clean compile assembly:single`   
3. `java ([optional but may be necessary] -Xmx16384m) -jar BigMechanismTableReader-0.0.1-jar.with-dependencies.jar "(filename)" (0,1,2 or 3 depending on configuration)`


##Eclipse:
###To compile:
* If "Download Zip" from github:  
  1. Make sure to have M2Eclipse, >=JDK1.8 installed (as of now it can be compiled with JDK1.7  
  2. Import -> Existing Projects into Workspace (can use zip file)  
  3. Right click on the project -> Maven -> Update Project

* If "git clone" from github:  
  1. Make sure to have M2Eclipse, >=JDK1.8 installed (as of now it can be compiled with JDK1.7)  
  2. Import -> Git -> Projects from Git  
  3. Use the git clone site `https://github.com/BigMechanismTableReading/TableReadingSystem.git  
  4. Right click on the project -> Maven -> Update Project 

####In Eclipse:
1. Right click on main.TableReader -> Run As... -> Run Configurations  
2. Arguments: "(filename)" (0,1,2 or 3 depending on configuration) 

####As jar:
1. Package project as a jar (choose TableReader.jar as your Main class) 
2. `java ([optional but may be necessary] -Xmx16384m) -jar (jarname)`
