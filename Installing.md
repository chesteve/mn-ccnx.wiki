***
[**Home**](https://github.com/carlosmscabral/mn-ccnx/wiki/Home) | [**Installing**](https://github.com/carlosmscabral/mn-ccnx/wiki/Installing) | Example | Links/Related Projects
***
Para instalar a **Mini-CCNx**, os passos abaixo devem ser seguidos.

***

### Qual é o equipamento necessário? 
 
  Você precisará basicamente de um laptop ou desktop rodando uma versão recente de alguma distribuição Linux (Ubuntu, Fedora). Nós recomendamos o UBUNTU. Para esse guia, foi utilizada a distribuição _UBUNTU 12.04 LTS - 64 bits_. Você também precisará ter privilégios administrativos nessa máquina, para poder obter e instalar pacotes extras e também executar a ferramenta. 

### Instalando o CCNx
  Na página do projeto [CCNx](www.ccnx.org), você encontrará todos os detalhes para a instalação em [https://www.ccnx.org/wiki/CCNx/InstallingCCNx](https://www.ccnx.org/wiki/CCNx/InstallingCCNx) . Para utilizar a ferramenta **Mini-CCNx**, você não precisa criar o script de inicialização citado (init script). Atente para os pacotes que são pré-requisitos, como citados na página, pois eles são, de fato, necessários.

### Obtendo e instalando o **Mini-CCNx**
  Para instalar nativamente o **Mini-CCNx** em sua máquina UBUNTU 12.04, você deve primeiro obter o código fonte da ferramenta.

`git clone git://github.com/carlosmscabral/mn-ccnx`

  Em seguida, instale com:

`mininet/util/install.sh -a`


