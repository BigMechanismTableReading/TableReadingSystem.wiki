#Directory Info
To run the full system requires the following directories in the home directory (home_dir in table.config):
files, fries, tables, papers and index_cards
The following files at the top level:  
pom.xml, drugsuffixes.txt, 
ipi.HUMAN.xrefs, names.tsv, uniprot-taxonomy%3A-Mammalia+%5B40674%5D-.tab, yeast.tab.
##files, papers, tables, index_cards
These directories contain inputs/output from an example TableReader run using table.config (pmc ids in relevantTest.txt). 
* files - contains the table html and excel documents 
* tables - the protobuf output from the files 
* papers - contains the html convered from nxml (in temp_nxml) 
* index_cards - the output from the system

#Packages
see individual packages READMEs for more details
The javadoc is in the doc folder

##config
An example table.config file and the Config class is here (to set configuration). You can use this table.config but make sure to specify the path

##extract


###extract.index

###extract lookup
This package contains utility classes used to ground entities

###extract.types
Reaction,Reaction Adder and all Reaction types

###extract.write



##main
Main classes (TableReader, RelevanceTester) that this project can be run from

##nxml12integration
Integrates [Reach system](https://github.com/clulab/reach)

##relevance

##tableBuilder

###tableBuilder.extract

##table contents
Contains all possible column contents, the ParticipantA class and dynamic typing

##utils

###utils.nxml



