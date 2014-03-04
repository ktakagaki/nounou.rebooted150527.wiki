The most standard way to interact with nounou is through a `nounou.DataReader` object.

### Intializing the reader Object
This can be initialized as a normal Java object, in the standard way:
```scala
//Scala
import nounou.DataReader
val readerObj = new DataReader()
```
```java
//java
import nounou.DataReader;
DataReader readerObj = new DataReader();
```
```Mathematica
(* Mathematica *)
(* use package (NounouM2)[http://github.com/ktakagaki/nounoum/] for an easier interface *)
Needs[ "JLink`"];
readerObj = JavaNew[ "nounou.DataReader" ];
```
```MatLab
%MatLab
import nounou.DataReader;
readerObj = DataReader();
```

### Loading data into the reader object


### Accessing data from the reader object