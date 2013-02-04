***
[**Home**](https://github.com/carlosmscabral/mn-ccnx/wiki/Home) | [**Installing**](https://github.com/carlosmscabral/mn-ccnx/wiki/Installing) | Example | Links/Related Projects
***

To install the **Mini-CCNx**, follow the steps below. All of then are required!

### What equipment will I need ? 
 
Basically, you'll need a laptop/desktop with a recent Linux distro (Ubuntu, Fedora). We recommend Ubuntu. For this guide, the _Ubuntu 12.04 LTS_ was used. Also, note that you'll need administrative privileges in order to download and install extra packages and also to execute **Mini-CCNx**.

### Installing CCNx

Each node in **Mini-CCNx** will run the official implementation of CCNx. Let's get it.

In the [Project CCNx](www.ccnx.org) webpage, you'll find all the details for installing the CCNx. See [Installing CCNx](https://www.ccnx.org/wiki/CCNx/InstallingCCNx). To use **Mini-CCNx** you won't need to create the init script as outlined in the prior link. But please, pay attention to the necessary pre-requisite packages, as they are, indeed, necessary.


### Obtendo e instalando o **Mini-CCNx**
  Para instalar nativamente o **Mini-CCNx** em sua máquina UBUNTU 12.04, você deve primeiro obter o código fonte da ferramenta.

`git clone git://github.com/carlosmscabral/mn-ccnx`

  Em seguida, instale com:

`mininet/util/install.sh -a`

