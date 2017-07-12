# Corpus

TED corpus en-de-ro-it-nl made available for the IWSLT 2017 translation task

Training in the 5 languages:
9161 articles, 7945 in the intersection, 9681 in the union

    UNION
        - Normalitzo
    for j in "en" "de" "ro" "it" "nl"; do for i in *.$j; do perl ~/soft/mosesdecoder/scripts/tokenizer/normalize-punctuation.perl -l $j < $i > $i.norm ; done ;done
        - i matxaco els anteriors
    rename -f 's/.norm//' *norm
        - Creo fitxers buits per quan manca una llengua
    for i in $(cat llista2) ; do for j in "en" "de" "ro" "it" "nl"; do if [[ ! -f $i.$j ]]; then touch $i.$j; fi; done; done

## Polytopic models

Mallet on the *intersection* of the TED corpora in the 5 languages with parameters:
	
	private int numTopics = 100;
	private float alpha =  0.1f; 
	private int iters = 2000;
	// optimisation
	private int interval =  10;
	private int burning =  20;

Mallet on the *union*

	private int numTopics = 100;
	private float alpha =  0.1f; 
	private int iters = 1500;
	// optimisation
	private int interval =  10;
	private int burning =  20;
