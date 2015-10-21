#Methods
Two methods are available as entry points into the Table Reading System. Both are in main.TableReader   
1. `public static void extractFromList (ArrayList<Integer> PMCIDs, int extractType)`  
1.    * PMCIDs - an `ArrayList<Integer>` of the PMCIDs (from PubMed) you wish to use
1.    * extractType - int which corresponds to extraction type   
1.     0: full Creates the tables from the original files, determines relevance 
1.  	then extracts information and writes to index cards   
1.     1: partial Uses already made protobufs and determines relevance 
1.  	then extracts information and writes to index cards   
1.     2: HTML partial For HTML Tables only Uses already made protobufs and determines 
1.  	relevance then extracts information and writes to index cards   
1.     3: Excel partial For Excel Tables only Uses already made protobufs and 
1.  	determines relevance then extracts information and writes to index cards   
1. `public static void extractFromFile(File ids, int extractType)`



