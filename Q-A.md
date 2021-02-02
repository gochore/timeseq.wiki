## Why do not support complex?

It is impossible to compare two complex64 or complex128 like `1*0i < 2*0i`, so some methods like `Max`, `Min`, `Percentile` can not be implemented.