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
Loading data is pretty straight forward. See [here](https://github.com/ktakagaki/nounou/wiki/Supported-formats) for a list of supported data formats.
```scala
//Scala
readerObj.load( "path_to_filename.ncs" )
```
```Mathematica
readerObj@load[ "path_to_filename.gsh" ];
```

Once the data is loaded...
* Data (data traces) can be accessed via the ```readerObj.data[]``` method.
  (this output can be modified, such as with a filter. See section "Accessing data..." below.)
  Original raw data can be accessed via the ```readerObj.dataORI[]``` method.
* Auxilliary data can be accessed via the ```readerObj.dataAux[]``` method.
* Event data (e.g. from a Neuralynx ".nev" file) can be accessed via the ```readerObj.events[]``` method.
* Spike data can be accessed via the ```readerObj.spikes[]``` method.

### Accessing data from the reader object

