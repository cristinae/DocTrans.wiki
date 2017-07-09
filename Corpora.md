## General steps

* Documents with less than 5 sentences are not considered (this was important for Europarl)
* Normalisation done with a modified version of Moses' normalize-punctuation.perl
* Coreference annotation in English with Stanford tool (therefore tokenisation)
* Topic modelling with Mallet (on coreference pre-processed corpus)
* Tokenisation for German with moses tool
* Truecaser trained with WP+EP for German, annotated corpus+WP for English


## German-English

| Corpus 	| Documents    | Sentences | CorefMentions | UsedMentions | AdditionalToks | PreTokenised  |
|--------	|----------:   |----------:| ------------:|--------------:| ------------:| --------------: |
| Europarl     	|   3,622      |  1,952,708| 4,570,736    | 3,622,533     | 17,946,263    |   NO      |
| NewsCommentary|   6,257      |    240,726|   389,878    |   306,890     |    798,573    |   NO       |
| TED      	|   1,590      |    198,290|   398,414    |   314,978     |    844,546    |   NO       |  
| JRC-Acquis    |  11,889      |    719,080| 1,046,329    |   638,851     |  2,087,196    |   NO       |                        
| EMEA      	|   1,910      |    842,962|   335,594    |   193,572     |    563,059    |   YES     |
| total         |  25,269

### Topic modeling included

We need the corpus to be compatible with the coreference one for comparison reasons, i.e., validation and internal test sets should be equal.

      paste all.tc.de all.Topic7.en all.Topic100.en all.coref.en > all.3components.ende
      sort all.3components.ende | uniq > all.3components.uniq.ende
      all.3components.uniq.clean.ende: top-k removed

      seq 1 3221779 > all.clean
      shuf all.clean > all.clean.randomrank
      paste all.clean.randomrank all.3components.uniq.clean.ende > all.3components.uniq.clean2sort.ende
      sort -n -k1 all.3components.uniq.clean2sort.ende > all.3components.uniq.sorted.ende

      wc -l all*
         3.953.766 all.3components.ende
         3.234.542 all.3components.uniq.ende
         3.234.472 all.3components.uniq.clean.ende
         3.234.472 all.3components.uniq.sorted.ende

With only coreference chains, there are less uniq elements

      wc -l all*
         3.953.766 all.3components.ende
         3.221.935 all.3components.uniq.ende
         3.221.779 all.3components.uniq.clean.ende
         3.221.779 all.3components.uniq.sorted.ende

Sentences < 60 tokens for coref method 1 (all):

      perl ~/soft/mosesdecoder/scripts/training/clean-corpus-n.perl all.coref.sorted.tc en de all.coref.sorted.tc.60 1 60
      perl CalaixDeSastre/utils/extractLines.perl llista.clean60 all.tags.topic100.sorted.en > all.tags.topic100.sorted.60.en

      paste all.coref.sorted.tc.60.de all.coref.sorted.tc.60.en all.tags.topic100.sorted.60.en all.tags.topic7.sorted.60.en > all.sorted.tc.60.both

      wc -l all.sorted.tc.60.both
         2.855.536 all.sorted.tc.60.both

And for coref method 2 (only heads):

      wc -l *60*
        3.010.612 all.coref.sorted.tc.60.de
        3.010.612 all.coref.sorted.tc.60.en
        3.010.612 all.Topic100.sorted.tc.60.en

Subsets

      head -n -10000 all.sorted.tc.60.both > training.en-de.sorted.tc.60.both
      tail -n 10000 all.sorted.tc.60.both > sets.en-de.sorted.tc.60.both
      head -n -2000 sets.en-de.sorted.tc.60.both > validation.en-de.sorted.tc.60.both
      tail -n 2000 sets.en-de.sorted.tc.60.both > test.en-de.sorted.tc.60.both

      wc -l *both
         2.845.536 training.en-de.sorted.tc.60.both
             8.000 validation.en-de.sorted.tc.60.both
             2.000 test.en-de.sorted.tc.60.both

      cut -f1 training.en-de.sorted.tc.60.both > docCorpus.en-de.60.coref.de
      cut -f2 training.en-de.sorted.tc.60.both > docCorpus.en-de.60.coref.en
      cut -f3 training.en-de.sorted.tc.60.both > docCorpus.en-de.60.t100tag.en
      cut -f4 training.en-de.sorted.tc.60.both > docCorpus.en-de.60.t7tag.en

      cut -f1 validation.en-de.sorted.tc.60.both > docCorpus.en-de.60.coref.val.de
      cut -f2 validation.en-de.sorted.tc.60.both > docCorpus.en-de.60.coref.val.en
      cut -f3 validation.en-de.sorted.tc.60.both > docCorpus.en-de.60.t100tag.val.en
      cut -f4 validation.en-de.sorted.tc.60.both > docCorpus.en-de.60.t7tag.val.en

      cut -f1 test.en-de.sorted.tc.60.both > docCorpus.en-de.60.coref.test.de
      cut -f2 test.en-de.sorted.tc.60.both > docCorpus.en-de.60.coref.test.en
      cut -f3 test.en-de.sorted.tc.60.both > docCorpus.en-de.60.t100tag.test.en
      cut -f4 test.en-de.sorted.tc.60.both > docCorpus.en-de.60.t7tag.test.en


### Corpus Statistics

| Corpus 	| Documents | Sentences | UsedMentions (/sent.)| AdditionalToks |
|--------	| --------: |----------:| -----------------:|--------------: |
| Training     	|  ?        | 2,845,536 |   7,877,998 (2.8) |     11,619,869 |
| Validation    |  ?        | 8,000     |      22,268 (2.8) |         32,858 |
| Test1     	|  ?        | 2,000     |       5,642 (2.8) |          8,391 |
| News 2013     |  52       | 3,000     |      10,537 (3.5) |         14,353 |



## Spanish-English

| Corpus 	| Documents    | Sentences | CorefMentions | UsedMentions | AdditionalToks |PreTokenised  |
|--------	|----------:   |----------:|:------------:|--------------:|---------------:|--------------: |
| Europarl     	|   3,873      | 1,998,678 |  4,675,865   |   3,704,839   |  18,372,489    |      NO      |
| NewsCommentary|   6,845      |   258,101 |    429,156   |     338,405   |     883,737    |      NO       |
| TED      	|   1,795      |   219,393 |    451,724   |     357,809   |     951,097    |      NO       |  
| JRC-Acquis    |  11,840      |   805,451 |  1,049,983   |     643,423   |   2,152,401    |      NO       |                        
| EMEA      	|   1,893      |   870,403 |    352,051   |     203,641   |     662,774    |      YES     |
| total         |  26,246


### Topic modeling included

Building the corpus

      paste all.en-es.tc.es all.tagsTopic7.en all.tagsTopic100.en all.en-es.coref.tc.en > all.3components.enes 
      sort all.3components.enes | uniq > all.3components.uniq.enes
      all.3components.uniq.clean.enes: top-k removed

      seq 1 3278938 > all.clean
      shuf all.clean > all.clean.randomrank
      paste all.clean.randomrank all.3components.uniq.clean.enes > all.3components.uniq.clean2sort.enes
      sort -n -k1 all.3components.uniq.clean2sort.enes > all.3components.uniq.sorted.enes

      wc -l all.3*
         4,152,026 all.3components.enes
         3,279,269 all.3components.uniq.enes
         3,278,938 all.3components.uniq.clean.enes
         3,278,939 all.3components.uniq.sorted.enes

      perl ~/soft/mosesdecoder/scripts/training/clean-corpus-n.perl all.coref.sorted en es all.coref.sorted.tc.60 1 60
      Input sentences: 3278938  Output sentences:  3017896

      paste all.coref.sorted.tc.60.es all.coref.sorted.tc.60.en all.Topic100.sorted.60.en all.Topic7.sorted.60.en > all.sorted.tc.60.both

Subsets

      head -n -10000 all.sorted.tc.60.both > training.en-es.sorted.tc.60.both
      tail -n 10000 all.sorted.tc.60.both > sets.en-es.sorted.tc.60.both
      head -n -2000 sets.en-es.sorted.tc.60.both > validation.en-es.sorted.tc.60.both
      tail -n 2000 sets.en-es.sorted.tc.60.both > test.en-es.sorted.tc.60.both
   
      wc -l *both
         3,017,896 all.sorted.tc.60.both
         3,007,896 training.en-es.sorted.tc.60.both
            10,000 sets.en-es.sorted.tc.60.both
             8,000 validation.en-es.sorted.tc.60.both
             2,000 test.en-es.sorted.tc.60.both

      
      cut -f1 training.en-es.sorted.tc.60.both > docCorpus.en-es.60.coref.de
      cut -f2 training.en-es.sorted.tc.60.both > docCorpus.en-es.60.coref.en
      cut -f3 training.en-es.sorted.tc.60.both > docCorpus.en-es.60.t100tag.en
      cut -f4 training.en-es.sorted.tc.60.both > docCorpus.en-es.60.t7tag.en

      cut -f1 validation.en-es.sorted.tc.60.both > docCorpus.en-es.60.coref.val.de
      cut -f2 validation.en-es.sorted.tc.60.both > docCorpus.en-es.60.coref.val.en
      cut -f3 validation.en-es.sorted.tc.60.both > docCorpus.en-es.60.t100tag.val.en
      cut -f4 validation.en-es.sorted.tc.60.both > docCorpus.en-es.60.t7tag.val.en

      cut -f1 test.en-es.sorted.tc.60.both > docCorpus.en-es.60.coref.test.de
      cut -f2 test.en-es.sorted.tc.60.both > docCorpus.en-es.60.coref.test.en
      cut -f3 test.en-es.sorted.tc.60.both > docCorpus.en-es.60.t100tag.test.en
      cut -f4 test.en-es.sorted.tc.60.both > docCorpus.en-es.60.t7tag.test.en
