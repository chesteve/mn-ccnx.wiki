***
[**Home**](https://github.com/carlosmscabral/mn-ccnx/wiki/Home) | [**Installing**](https://github.com/carlosmscabral/mn-ccnx/wiki/Installing) | [**Tutorial**](https://github.com/carlosmscabral/mn-ccnx/wiki/Tutorial) | [**GUI**](https://github.com/carlosmscabral/mn-ccnx/wiki/GUI) | [**Node Classes**](https://github.com/carlosmscabral/mn-ccnx/wiki/Node-Classes) | [**Topology Generators**](https://github.com/carlosmscabral/mn-ccnx/wiki/Topology-Generators) | [**Routing**](https://github.com/carlosmscabral/mn-ccnx/wiki/Routing) | [**Publications**](https://github.com/carlosmscabral/mn-ccnx/wiki/Publications) | [**Related Projects**](https://github.com/carlosmscabral/mn-ccnx/wiki/Related-Projects)
***

![logo](http://i1295.photobucket.com/albums/b623/carlosmscabral/miniccnx_zpsda0d3a0a.jpg)

Welcome to the **Mini-CCNx** wiki!


**Mini-CCNx** is a tool for agile prototyping of Information Centric Networks (ICN) based on the Content-Centric Network (CCN) model. 

With it, you'll be able to build several CCN topologies, each with hundreds of nodes, with great agility and flexibility. These topologies can be run directly on your laptop/desktop, in a local VM or in cloud. 
And the best is: the code you run on **Mini-CCNx** is the same code that you'll use in a real network.
This really adds a realistic behavior to your tests. 

Each **Mini-CCNx** node (host or router) runs the official [_Project CCNx_](www.ccnx.org)'s code (the daemon _ccnd_), so you'll be using the official CCN implementation.

**Mini-CCNx** is a fork of [_Mininet-HiFi_](http://mininet.github.com) and extends it to bring it to the ICN world. **Mini-CCNx** has all the advantages of Mininet, such as Containter-Based Emulation, _cgroups_, and flexibility. But it does much more: 
*  smooth integration with the official CCNx implementation using new node classes ( _CCNHost_, _CCNRouter_, _CPULimitedCCNHost_ );
*  FIB implementation;
*  simple configuration with text files or GUI;
*  FIB entries added automatically with text configuration file;
*  sample topologies, topology generators with scripts;
*  change link parameters such as delay, loss and bandwidth;
*  and more!

We really believe **Mini-CCNx** will be able to drive new possibilities in CCNx testing and development in several aspects:
* _routing_: with **Mini-CCNx**, it's very easy (and fast!) to build new topologies or even add dynamic link changes (links up/down). Therefore, this will be useful for those testing new routing strategies for CCN;
* _caching_: because of the same reasons outlined above, it should be easy to check the behavior of dynamic caching strategies in different scenarios and topologies;
* _apps_: how does my content-oriented application work in a wireless link? This will be easy to answer using **Mini-CCNx**'s link editor, inserting losses on the desired links.

## Contacts

We intend to create a discussion list soon. Please, use the github issue report functionalities and/or contact the main author Carlos Cabral (cabral@dca.fee.unicamp.br) and Prof. Christian Esteve Rothenberg (chesteve@dca.fee.unicamp.br)!