###Before running make sure:
1. To run the full system requires the following directories in the home directory specified in table.config:
  * files, tables, papers and index_cards  
2. The following files at the top level:  
  * pom.xml, drugsuffixes.txt, 
  * ipi.HUMAN.xrefs, names.tsv, uniprot-taxonomy%3A-Mammalia+%5B40674%5D-.tab, yeast.tab.
3. If you are starting with .tar.gz files (downloaded from PubMed):
  * Use targz2html.jar to extract tables from nxml (and convert to html tables) and put the .html files and excel files into their respective folders (papers and files). See [[Starting with .tar.gz files]]

###To run:  
 
TableReader requires one input:  table.config
In table.config:
* input_list=file name of the file with the list of PMCID's
* log_file=where the log should be written to
* home_dir=the home directory where papers,files,tables and index_cards will be written to
* make_table=true if you want to make protobuf tables or false if you want to use ones in file
* simple_reaction=false if you want to make relevancy test stricter (recommended) 
* print_output=false if you want all the output to be written to files (log.txt, system.output.txt, system.error.txt)
* reaction_class=type of reaction (not currently used)

##To use in code:
1. intitialize TableReader (can use `init(String[] args)`)
2. `Extractor.extractFromList(ArrayList<Integer> pmc_ids)` or `Extract.extractFromID(Integer pmc_id)`

##To compile and run Command Line:   
1. `git clone https://github.com/BigMechanismTableReading/TableReadingSystem.git`  
2. `mvn clean compile assembly:single`   
3. `java ([optional but may be necessary] -Xmx16384m) -jar BigMechanismTableReader-0.0.1-jar.with-dependencies.jar table.config`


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
2. Arguments: table.config

####As jar:
1. Package project as a jar (choose TableReader.jar as your Main class) 
2. `java ([optional but may be necessary] -Xmx16384m) -jar (jarname)`
