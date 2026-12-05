# Typo-tolerant autocomplete with a trie and a noisy channel

![Pipeline](figures/fig_pipeline.png)

The pipeline on the query `moud` with at most one edit (*k* = 1). In panel 1, the black part of each word is the prefix matched to the query and the grey letters are the completion.

Given a mistyped prefix, the program finds the dictionary words whose beginning is within *k* edits of it, then ranks them with a noisy channel model [[1](#references)].

## Try it

```
$ python src/demo.py
Enter a word : recieve
recieve : 24.21%
recieved : 23.31%
received : 17.08%
receive : 16.76%
reciever : 6.25%
```

## How it works

1. Trie search (`Trie.get_noise`, [src/trie.py](src/trie.py)). The trie is walked depth first, with one row of the edit distance table per node. A branch is dropped when every value of its row is above *k*.
2. Edit labelling (`Trie._label`). Each candidate gets the edit, if any, that links the query to the start of the word: substitution, insertion, deletion or transposition.
3. Ranking ([src/noisy_channel.py](src/noisy_channel.py)). Each candidate *w* gets the score log P(*w*) + log P(*x* | *w*). P(*w*) comes from the word frequencies and P(*x* | *w*) from the confusion matrices of [[1](#references)]. A softmax turns the scores into probabilities.

## Results

`benchmarks/bench.py` checks that `get_noise` returns the same words as a brute-force search.

### Against SymSpell

SymSpell [[2](#references)] indexes the deletions of every dictionary word. Our version ([src/symspell.py](src/symspell.py)) indexes the deletions of every prefix.

| 333,333 words, *k* = 2 | trie    | SymSpell |
| ---------------------- | ------- | -------- |
| memory                 | 0.18 GB | 5.07 GB  |
| build time             | 1.21 s  | 36.5 s   |
| latency, \|q\| = 7     | 43.1 ms | 1.46 ms  |

![Memory and latency against SymSpell](figures/fig_tradeoff.png)

### Against the naive baseline

The naive baseline generates every string within *k* edits of the query [[4](#references)].

![Cost by prefix length](figures/fig_prefix_length.png)

Timings come from one machine (Intel x86-64, Windows, Python 3.12) and change with the hardware.

### Recall

Dictionary of 50,000 words, *k* = 2. A pair counts as found if the correct word is among the candidates. The query is the first |q| letters of the misspelling. 95 % Wilson intervals in brackets.

| \|q\|     | testset1            | testset2            | spell-errors        |
| --------- | ------------------- | ------------------- | ------------------- |
| 3         | 21.7 % [13.1, 33.6] | 15.0 % [8.1, 26.1]  | 26.6 % [21.9, 31.9] |
| 5         | 78.2 % [65.6, 87.1] | 43.1 % [31.2, 55.9] | 41.8 % [36.0, 47.9] |
| 7         | 83.3 % [69.4, 91.7] | 69.2 % [55.7, 80.1] | 54.4 % [47.4, 61.3] |
| full word | 98.3 % [91.1, 99.7] | 96.7 % [88.6, 99.1] | 66.7 % [61.1, 71.8] |

## Reproducing

```bash
pip install -r requirements.txt

python src/demo.py                  # interactive demo

# correctness, recall on testset1, latency, SymSpell
python benchmarks/bench.py --scale-check
# recall on the two other test sets
python benchmarks/bench.py --skip test bench symspell --testset testset2
python benchmarks/bench.py --skip test bench symspell --testset errors --pairs 300
# memory and build time
python benchmarks/bench_memory.py
```

The results are written to `results/`.

To recompute the letter counts from the Brown corpus:

```bash
pip install -r train/requirements.txt
python -m nltk.downloader brown
python train/char_counts.py
```

## Data

| File | Source |
| --- | --- |
| `data/dict/en_freq.txt` | [count_1w.txt](https://norvig.com/ngrams/count_1w.txt) [[3](#references)] |
| `data/test/spell-testset1.txt` | [spell-testset1.txt](https://norvig.com/spell-testset1.txt) [[4](#references)] |
| `data/test/spell-testset2.txt` | [spell-testset2.txt](https://norvig.com/spell-testset2.txt) [[4](#references)] |
| `data/test/spell-errors.txt` | [spell-errors.txt](https://norvig.com/ngrams/spell-errors.txt) [[3](#references)] |
| `data/matrices/del.csv`, `insert.csv`, `sub.csv`, `rev.csv` | the tables of [[1](#references)] |
| `data/matrices/count_unigram.csv`, `count_bigram.csv` | letter counts on the Brown corpus, from `train/char_counts.py` |

## References

1. M. D. Kernighan, K. W. Church, W. A. Gale. [A Spelling Correction Program Based on a Noisy Channel Model](https://aclanthology.org/C90-2036/). COLING 1990.
2. W. Garbe. [SymSpell](https://github.com/wolfgarbe/SymSpell).
3. P. Norvig. [Natural Language Corpus Data](https://norvig.com/ngrams/).
4. P. Norvig. [How to Write a Spelling Corrector](https://norvig.com/spell-correct.html).

## Authors

Younes Boufouss, Fares Shretah
