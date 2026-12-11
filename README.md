# PythonUtilities

Small standalone Python helpers that were useful in more than one project. Each file is independent and uses only the standard library.

**Status:** archived personal utilities, no active development.

## `snake_case_refactor.py` — `refactor_names(old_names: list) -> list`

Converts a list of identifiers to `snake_case`. Use with caution: an all-uppercase name is simply lowercased, and a trailing uppercase letter becomes a separate word.

```bash
python snake_case_refactor.py   # prints a sample list before and after
```

```python
from snake_case_refactor import refactor_names

refactor_names(["testeId", "twoUpperCases", "ONLYUPPERCASE"])
# ['teste_id', 'two_upper_cases', 'onlyuppercase']
```

## `comparator_of_nucleotides.py` — `nucleoToDinucleo(seq)` and `comparador(seq1, seq2)`

`nucleoToDinucleo` splits a nucleotide sequence into dinucleotides; `comparador` compares two sequences pair by pair and returns a dict `{index: [equal, pair_from_seq1, pair_from_seq2]}`.

```python
nucleoToDinucleo("AUGC")           # ['AU', 'GC']
comparador("AUGCAA", "AUGGAA")     # {0: [True, 'AU', 'AU'], 1: [False, 'GC', 'GG']}
```

Known limitations:

- sequences must have an even length (an odd length raises `IndexError`) and both sequences should have the same length — pad them first;
- the last dinucleotide is not compared;
- the module runs a sample comparison at import time.
