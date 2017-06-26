### Cleaning

* The head of a chain is not considered (as it can belong to more than one chain and it is less probable that it needs disambiguation)

* The/the, and 's are removed from the coreference mentions

* Only mentions with less than 4 words are considered

	@DocTrans/src/main/java/cat/trachemys/coref/CorefMarkerStandford.java

	   	if(tempClean.split("\\s+").length>3){
	   		continue;
	   	}

#### First system

* The complete chain without duplicates is used for each mention

* Observation: too much noise. The NMT system just ignored most of the info

#### Second system

* Pronoum "I" is not enriched with the coreference info

* Only the head of a chain is added to a mention



