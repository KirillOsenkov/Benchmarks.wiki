Welcome to the Benchmarks wiki!

SortDictionary:
|                        Method |       Mean |    Error |   StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------------------------ |-----------:|---------:|---------:|-------:|------:|------:|----------:|
| SortInPlaceCopyToKeyValuePair |   757.7 ns |  5.02 ns |  4.69 ns | 0.0210 |     - |     - |      88 B |
|         SortedListConstructor |   912.2 ns |  9.45 ns |  7.38 ns | 0.0381 |     - |     - |     160 B |
|                 SortedListAdd |   987.3 ns |  7.37 ns |  6.90 ns | 0.0381 |     - |     - |     160 B |
|       SortInPlaceKeyValuePair | 1,043.0 ns | 19.18 ns | 16.02 ns | 0.0267 |     - |     - |     112 B |
|             SortInPlaceLambda | 1,043.8 ns | 10.67 ns |  9.98 ns | 0.0267 |     - |     - |     112 B |
|        SortInPlaceMethodGroup | 1,052.1 ns |  5.81 ns |  5.43 ns | 0.0343 |     - |     - |     144 B |
|              SortedDictionary | 2,241.1 ns |  7.65 ns |  5.97 ns | 0.0916 |     - |     - |     389 B |
|            SortWhileProducing | 2,712.3 ns | 16.36 ns | 15.30 ns | 0.0153 |     - |     - |      68 B |
|                    Enumerable | 2,900.2 ns | 20.54 ns | 17.15 ns | 0.0229 |     - |     - |     108 B |
|                       OrderBy | 4,197.6 ns | 48.90 ns | 45.74 ns | 0.0610 |     - |     - |     260 B |