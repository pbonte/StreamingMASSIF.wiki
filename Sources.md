# Streaming MASSIF Sources

We define some prebuilt sources that allow you to subscribe to data streams that can be processed by Streaming MASSIF:

## FileSource

A FileSource allows you to easily stream data from a file line by line. It takes two parameters:
* fileName: the location of the file that should be streamed line by line.
* timeOut: the amount of time that should be kept between each line is sent to the platform.

FileSource example:
```
String fileName=...
long timeOut=...
FileSource fsource = new FileSource(fileName,timeOut);
PipeLineComponent sourceComp = new PipeLineComponent(fsource,Collections.singletonList(windowComp));
fsource.stream();
```
