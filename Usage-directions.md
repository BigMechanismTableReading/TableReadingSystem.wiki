To produce index cards you can use the generated jar, run the code from Eclipse (in [[Compiling and Running]]) or use the two Methods below in your own code.

##Methods
Two methods are available as entry points into the Table Reading System. Both are in main.TableReader   
1. `public static void extractFromList (ArrayList<Integer> PMCIDs, int extractType)`  
2. `public static void extractFromFile(File ids, int extractType)`
  * PMCIDs - an `ArrayList<Integer>` of the PMCIDs (from PubMed) you wish to use   
  * extractType - int which corresponds to extraction type   
  0: full Creates the tables from the original files, determines relevance then extracts information and writes to index cards   
  1: partial Uses already made protobufs and determines relevance then extracts information and writes to index cards   
  2: HTML partial For HTML Tables only Uses already made protobufs and determines relevance then extracts information and writes to index cards   
  3: Excel partial For Excel Tables only Uses already made protobufs and determines relevance then extracts information and writes to index cards
