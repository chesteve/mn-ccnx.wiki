***
[**Home**](https://github.com/carlosmscabral/mn-ccnx/wiki/Home) | [**Installing**](https://github.com/carlosmscabral/mn-ccnx/wiki/Installing) | [**Tutorial**](https://github.com/carlosmscabral/mn-ccnx/wiki/Tutorial) | [**GUI**](https://github.com/carlosmscabral/mn-ccnx/wiki/GUI) | [**Node Classes**](https://github.com/carlosmscabral/mn-ccnx/wiki/Node-Classes) | [**Topology Generators**](https://github.com/carlosmscabral/mn-ccnx/wiki/Topology-Generators) | [**Tech Reports**](https://github.com/carlosmscabral/mn-ccnx/wiki/Tech-Reports) | [**Related Projects**](https://github.com/carlosmscabral/mn-ccnx/wiki/Related-Projects)
***

Inside the *ccn_utils* directory, **Mini-CCNx** provides 2 automatic topology generators, namely mesh and linear.

### generate_mesh.py

Execute 

`generate_mesh.py -h`  

and you'll have:

`Usage: generate_mesh num_nodes [template_file]`  
    `Generates template_file with a full mesh topology with num_nodes`  
    `If no template_file is given, will write to default`  
    `file miniccnx.conf in the current directory.`  
