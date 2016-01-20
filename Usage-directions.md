To produce index cards you can use the method below in your own code. Please see requirements and instructions in [[Compiling and Running]] before this.

##Method
`Extractor.extractFromList(ArrayList<Integer> pmc_ids)`
* pmc_ids - an `ArrayList<Integer>` of the PMCIDs (from PubMed) you wish to use  
* requires TableReader to be initialized with `TableReader.init(String configFile)` or `TableReader.init()` if you use the default table.config in the top directory 

