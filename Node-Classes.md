***
[**Home**](https://github.com/carlosmscabral/mn-ccnx/wiki/Home) | [**Installing**](https://github.com/carlosmscabral/mn-ccnx/wiki/Installing) | [**Tutorial**](https://github.com/carlosmscabral/mn-ccnx/wiki/Tutorial) | [**GUI**](https://github.com/carlosmscabral/mn-ccnx/wiki/GUI) | [**Tech Reports**](https://github.com/carlosmscabral/mn-ccnx/wiki/Tech-Reports) | [**Related Projects**](https://github.com/carlosmscabral/mn-ccnx/wiki/Related-Projects)
***

Below we show a simple class diagram with the node classes implemented by **Mini-CCNx**:

![class](http://i1295.photobucket.com/albums/b623/carlosmscabral/class_diagram_zps5edb0d40.png)

**Mini-CCNx** brings three new nodes to Mininet: _CCNHost_, _CPULimitedCCNHost_ and _CCNRouter_ (the blue ones in the figure).

#### CCNHost

Extends the basic _Host_ class. 

* Configures the _ccnd_ socket, log file, port and starts the _ccnd_ daemon. 
* From the parser, configures two news parameters for the host: 
* * FIB: