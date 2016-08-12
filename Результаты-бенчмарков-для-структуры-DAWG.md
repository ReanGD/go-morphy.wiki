Результаты прогона однинаковых бенчмарков для моей реализации на Golang и [DAWG-Python](https://github.com/pytries/DAWG-Python) ([v0.7.2](https://github.com/pytries/DAWG-Python/releases/tag/0.7.2)) выполненные на одной машине:

| Name | Golang 1.6.2 | Pypy3 2.4 |
| ------------- | ------------- | ------------- |
| dict get() (hits) | 6.564M ops/sec | 8.375M ops/sec |
| DAWG get() (hits) | not supported | not supported |
| BytesDAWG get() (hits) | 0.787M ops/sec | 0.304M ops/sec |
| RecordDAWG get() (hits) | 0.646M ops/sec | 0.257M ops/sec |
| IntDAWG get() (hits) | 4.869M ops/sec | 1.369M ops/sec |
|||
| dict get() (misses) | 4.778M ops/sec | 5.703M ops/sec |
| DAWG get() (misses) | not supported | not supported |
| BytesDAWG get() (misses) | 6.516M ops/sec | 0.878M ops/sec |
| RecordDAWG get() (misses) | 7.601M ops/sec | 0.877M ops/sec |
| IntDAWG get() (misses) | 11.794M ops/sec | 1.574M ops/sec |
|||
| dict contains (hits) | 6.418M ops/sec | 7.679M ops/sec |
| DAWG contains (hits) | 6.013M ops/sec | 1.405M ops/sec |
| BytesDAWG contains (hits) | 4.935M ops/sec | 0.948M ops/sec |
| RecordDAWG contains (hits) | 5.034M ops/sec | 0.979M ops/sec |
| IntDAWG contains (hits) | 5.483M ops/sec | 1.381M ops/sec |
|||
| dict contains (misses) | 4.860M ops/sec | 5.766M ops/sec |
| DAWG contains (misses) | 10.721M ops/sec | 1.673M ops/sec |
| BytesDAWG contains (misses) | 10.587M ops/sec | 1.662M ops/sec |
| RecordDAWG contains (misses) | 10.058M ops/sec | 1.675M ops/sec |
| IntDAWG contains (misses) | 10.483M ops/sec | 1.670M ops/sec |
|||
| dict items() | not supported | 64.321 ops/sec |
| DAWG items() | not supported | not supported |
| BytesDAWG items() | 7.351 ops/sec | 0.749 ops/sec |
| RecordDAWG items() | 6.542 ops/sec | 0.724 ops/sec |
| IntDAWG items() | not supported | not supported |
|||
| dict keys() | not supported | 339.098 ops/sec |
| DAWG keys() | not supported | not supported |
| BytesDAWG keys() | 17.737 ops/sec | 0.913 ops/sec |
| RecordDAWG keys() | 18.486 ops/sec | 0.909 ops/sec |
| IntDAWG keys() | not supported | not supported |