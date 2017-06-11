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

### Corpus preparation

      cat *tc.de > docCorpus.coref.de
      wc  docCorpus.coref.*
          3,953,766   88,236,465  582,765,239 docCorpus.coref.de
          3,953,766  115,227,200  730,463,262 docCorpus.coref.en

      clean-corpus-n.perl docCorpus.coref en de docCorpus.coref.50 1 50
      Input sentences: 3,953,766  Output sentences:  3,339,672

      paste docCorpus.coref.50.en docCorpus.coref.50.de > docCorpus.coref.50.both
      uniq docCorpus.coref.50.both > docCorpus.coref.50.uniq.both
      shuf docCorpus.coref.50.uniq.both > docCorpus.coref.50.shuffed.both

      head -n -4000 docCorpus.coref.50.shuffed.both > docCorpus.coref.50.shuffed.training
      tail -n 4000 docCorpus.coref.50.shuffed.both > docCorpus.coref.50.shuffed.sets
      head -n 2000 docCorpus.coref.50.shuffed.sets > docCorpus.coref.50.shuffed.validation
      tail -n 2000 docCorpus.coref.50.shuffed.sets > docCorpus.coref.50.shuffed.test

      wc docCorpus.coref.50.shuffed.*
          3,333,244  129,499,261  815,833,286    docCorpus.coref.50.shuffed.training
              2,000       77,823      490,109    docCorpus.coref.50.shuffed.validation
              2,000       76,446      482,249    docCorpus.coref.50.shuffed.test

      cut -f1 docCorpus.coref.50.shuffed.training > docCorpus.coref.50.shuffed.en 
      cut -f2 docCorpus.coref.50.shuffed.training > docCorpus.coref.50.shuffed.de
      cut -f2 docCorpus.coref.50.shuffed.validation > docCorpus.coref.50.shuffed.val.de
      cut -f1 docCorpus.coref.50.shuffed.validation > docCorpus.coref.50.shuffed.val.en
      cut -f1 docCorpus.coref.50.shuffed.test > docCorpus.coref.50.shuffed.test.en
      cut -f2 docCorpus.coref.50.shuffed.test > docCorpus.coref.50.shuffed.test.de

#### Topic modeling

We need it compatible with the coreference one for comparison reasons, i.e., validation and internal test sets should be equal.

      paste all.tc.de all.Topic7.en all.Topic100.en all.coref.en > all.3components.ende
      sort all.3components.ende | uniq > all.3components.uniq.ende
      all.3components.uniq.clean.ende: top-k removed

      paste all.clean.randomrank all.3components.uniq.clean.ende > all.3components.uniq.clean2sort.ende
      sort -n -k1 all.3components.uniq.clean2sort.ende > all.3components.uniq.sorted.ende

      perl ~/soft/mosesdecoder/scripts/training/clean-corpus-n.perl all.coref.sorted.tc en de all.coref.sorted.tc.60 1 60
      (for i in `cat llista.clean60` ; do sed -n ${i}p  all.tags.topic7.sorted.en;  done;) > all.tags.topic7.sorted.60.en
      (for i in `cat llista.clean60` ; do sed -n ${i}p  all.sorted.tc.en;  done;) > all.sorted.tc.60.en

      wc -l all*
         3953766 all.3components.ende
         3234542 all.3components.uniq.ende
         3234472 all.3components.uniq.clean.ende
         3234472 all.3components.uniq.sorted.ende

### Corpus Statistics

     wc docCorpus.coref.50.shuffed*.??
        3,333,244  58,735,652 387,801,804     docCorpus.coref.50.shuffed.de
        3,333,244  70,763,609 428,031,482     docCorpus.coref.50.shuffed.en
            2,000      34,538     228,688     docCorpus.coref.50.shuffed.test.de
            2,000      41,908     253,561     docCorpus.coref.50.shuffed.test.en
            2,000      35,208     232,726     docCorpus.coref.50.shuffed.val.de
            2,000      42,615     257,383     docCorpus.coref.50.shuffed.val.en


## Spanish-English

| Corpus 	| Documents    | Sentences | CorefMentions | UsedMentions | AdditionalToks |PreTokenised  |
|--------	|----------:   |----------:|:------------:|--------------:|---------------:|--------------: |
| Europarl     	|   3,873      | 1,998,678 |  4,675,865   |   3,704,839   |  18,372,489    |      NO      |
| NewsCommentary|   6,845      |   258,101 |   429,156    |     338,405   |     883,737    |      NO       |
| TED      	|   1,795      |   219,393 |   451,724    |     357,809   |     951,097    |      NO       |  
| JRC-Acquis    |  11,840      |   805,451 |  1,049,983   |     643,423   |   2,152,401    |      NO       |                        
| EMEA      	|   3,786      |   870,403 |    352,051   |     203,641   |     662,774    |      YES     |

