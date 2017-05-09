### Cleaning

* The head of a chain is not considered (as it can belong to more than one chain and it is less probable that it needs desambiguation)

* The/the, and 's are removed from the coreference mentions

* Only mentions with less than 4 words are considered

	@DocTrans/src/main/java/cat/trachemys/coref/CorefMarkerStandford.java

	   	if(tempClean.split("\\s+").length>3){
	   		continue;
	   	}

