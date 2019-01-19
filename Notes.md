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

* Pronoun "I" is not enriched with the coreference info

* Only the head of a chain is added to a mention


#### Third system

* Pronoun "I" is not enriched with the coreference info

* We enrich pronominal mentions with the head of the chain

* We enrich nominal mentions with the gender of the head (NOMINAL, PROPER, LIST)

* The head itself is enriched with she/he/it/they depending on its gender and animacy



