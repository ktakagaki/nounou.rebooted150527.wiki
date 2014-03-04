The `nounou.data.XData` object is the parent object/interface for all continuous data trace access (i.e. electrophysiological traces or imaging pixel traces). This object will usually be loaded via the `nounou.DataReader` object, which holds an additional `nounou.data.XData` object for auxilliary data, an event data object (`nounou.XEvents`), and a spike object (`nounou.XSpikes`).

The following entries apply to the `nounou.data.XData` object, which can be obtained from the `nounou.DataReader` object as follows:
```Scala
val dataObj = dataReaderObj.data()
val filteredDataObj = dataReaderObj.dataFIR()
val originalRawDataObj = dataReaderObj.dataORI()
...
```

