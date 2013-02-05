***
[**Home**](https://github.com/carlosmscabral/mn-ccnx/wiki/Home) | [**Installing**](https://github.com/carlosmscabral/mn-ccnx/wiki/Installing) | [**Tutorial**](https://github.com/carlosmscabral/mn-ccnx/wiki/Executing) | Links/Related Projects
***

This will be a step-by-step guide of how to use **Mini-CCNx**. This tutorial assumes you already have **Mini-CCNx** installed. If that's not the case, please see [Installing](https://github.com/carlosmscabral/mn-ccnx/wiki/Installing).

The main executable, **miniccnx**, needs one argument, that is the **Mini-CCNx** configuration file. In this configuration file, you'll specify a lot of things, such as the hosts, routers, the links between them, the apps that will be executed on the hosts, FIB entries and CPU limit for each host/router. This configuration file is a simple text file, so it can be generated with your favorite editor or by your scripts.

Every **Mini-CCNx** configuration file has three sections, namely, _[hosts]_ , _[routers]_ and _[links]_. Below there's an example of a configuration file.

`[hosts] \n
[routers] \n 
[links] \n`