**POS tagger/chuncker, met behulp van nltk-trainer op basis van de cnll2002 Corpus. **

## Tagger:
python train_tagger.py conll2002 --fileids ned.train --classifier NaiveBayes
loading conll2002
using tagged sentences from ned.train
15806 tagged sents, training on 15806
training AffixTagger with affix -3 and backoff <DefaultTagger: tag=-None->
training <class 'nltk.tag.sequential.UnigramTagger'> tagger with backoff <AffixTagger: size=3988>
training <class 'nltk.tag.sequential.BigramTagger'> tagger with backoff <UnigramTagger: size=7799>
training <class 'nltk.tag.sequential.TrigramTagger'> tagger with backoff <BigramTagger: size=1455>
training ['NaiveBayes'] ClassifierBasedPOSTagger
Constructing training corpus for classifier.
Training classifier (202644 instances)
training NaiveBayes classifier
evaluating ClassifierBasedPOSTagger
accuracy: 0.967426
dumping ClassifierBasedPOSTagger to /home/tjalling/nltk_data/taggers/conll2002_NaiveBayes_aubt.pickle

## Chunker:
python train_chunker.py conll2002 --fileids ned.train --classifier NaiveBayes
loading conll2002
using chunked sentences from ned.train
15806 chunks, training on 15806
training ClassifierChunker with ['NaiveBayes'] classifier
Constructing training corpus for classifier.
Training classifier (202644 instances)
training NaiveBayes classifier
evaluating ClassifierChunker
ChunkParse score:
    IOB Accuracy:  95.4%
    Precision:     66.9%
    Recall:        71.9%
    F-Measure:     69.3%