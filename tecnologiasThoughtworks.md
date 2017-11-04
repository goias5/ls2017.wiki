1 - Pipeline as code
Ao sugerir pipeline como código, que deve ser adotado, está sendo sugerido que as conexões entre processamentos de dados conectados em série, em que a saída de uma conexão é a entrada da outra, devam ser feitas em código separado. Isto não quer dizer necessariamente uma outra linguagem de programação só para isto, embora existam linguagens imperativas de propósito geral que fazem este trabalho de configuração, e que podem ser usadas. Porém a adoção sugerida é de criar um código separado como arquivo de configuração da pipeline no seu repositório. Desta forma, há uma separação e identificação clara do código da pipeline da sua aplicação.  

https://www.gocd.org/2017/05/02/what-does-pipelines-as-code-really-mean.html  

15 - 
Ao sugerir a adoção de uma equipe de engenheiros de produto de plataforma, será uma equipe que irá cuidar especificamente da plataforma. Com a adoção das novas arquiteturas em nuvem, e em equipes grandes, se torna necessário e proveitoso ter uma equipe para cuidar somente da plataforma, facilitando o trabalho para o restante da equipe, que não irá precisar se importar com a plataforma, que se torna abstraída e preparada pra operação pela equipe de plataforma. Não é necessário separar a equipe de plataforma do restante da equipe no entanto, pode-se ter múltiplas responsabilidades delegadas.  
https://blog.wikimedia.org/2011/08/17/what-is-platform-engineering/  

https://medium.com/adobe-io/why-do-organizations-need-a-platform-team-910d79893e0a  

19 - 
Ao sugerir que seja evitado o REST anêmico, se trata de evitar uma arquitetura REST (Representational State Transfer) fraca, não de se evitar a arquitetura REST. REST é uma alternativa para SOAP (Simple Object Acess Protocol).  
SOAP se baseia na linguagem de marcação extensível XML(eXtensive Markup Language) para seu formato de mensagem. SOAP é um protocolo para troca de informações estruturadas em uma plataforma descentralizada e distribuída. Se baseia também em outros protocolos da camada de aplicação, em chamada de procedimento remoto (RPC) e protocolo de hipertexto (HTTP), para a negociação e transmissão de mensagens.
A chamada de procedimento remoto é uma tecnologia de comunicação entre processos que permite a um programa de computador chamar um procedimento em outro espaço de endereçamento, geralmente um computador conectado por uma rede. Por definição, a chamada remota corresponde a uma chamada local do ponto de vista da aplicação.  
Geralmente servidores SOAP são implementados utilizando-se servidores HTTP, embora isto não seja uma restrição para funcionamento do protocolo. As mensagens SOAP são documentos XML que aderem a uma especificação W3C.  
O HyperText Transfer Protocol é um protocolo de aplicação responsável pelo tratamento de pedidos e respostas entre cliente e servidor na World Wide Web. Funciona através de um modelo requisição e resposta, onde um navegador web, por exemplo, como cliente, faz a requisição de certa informação para um servidor web, e o servidor retorna uma mensagem resposta para o navegador web, que a interpreta e exibe o website na tela, ou outras informações quaisquer solicitadas e recebidas.
O protocolo SOAP possui um envelope, um cabeçalho e um corpo de mensagem, no seu protocolo. Já a arquitetura REST é um estilo de arquitetura de software que se opões a uma série de padrões. Uma aplicação ou arquitetura considerada RESTful é caracterizada por:  
- Estado e funcionalidade são divididos em recursos distribuídos;  
- Uma sintaxe universal para identificar os recursos. No REST, cada recurso é unicamente direcionado através de sua URI.
- No caso de hipermídia, tanto para informação da aplicação como para transições de estado da aplicação, a representação deste estado em uma arquitetura REST é tipicamente HTML ou XML. Por isso é facil navegar com um recurso REST a muitos outros, seguindo ligações, sem requerer o uso de registro ou outra infraestrutura adicional;  
- Cada recurso é unicamente endereçável usando um conjunto de comandos mínimo e uniforme, de operações bem definidas que se aplicam a todos os recursos de informação, tipicamente usando comandos HTTP como GET, POST, PUT, DELETE, pela internet;   
- Existe um protocolo cliente/servidor sem estado, em camadas, e suporta caching(armazenamento temporário de dados usados recentemente). Cada mensagem HTTP contém toda a informação necessária para compreender o pedido. Como resultado, nem o cliente e nem o servidor necessitam gravar nenhum estado das comunicações entre mensagens;  

Na prática, muitas aplicações baseadas em HTTP utilizam cookies e outros mecanismos para manter o estado da sessão. No entanto certas práticas como a reescrita de URLs, não é permitida pelas regras da arquitetura REST, e portanto não caracterizaria uma arquitetura RESTful, problema que contribuiria possivelmente para o REST anêmico, que é a sugestão a ser evitada pela Toughtworks;  
Esta é a arquitetura utilizada pela internet, e explica sua popularidade e facilidade de uso. Bastante popular para serviços web. Portanto deve-se evitar o REST anêmico, porém a arquitetura RESTful, ou seja, a arquitetura REST utilizada corretamente e devidamente, seguindo suas premissas, deve ser sim utilizada.  

https://pt.wikipedia.org/wiki/REST  
https://www.service-architecture.com/articles/web-services/representational_state_transfer_rest.html  
https://pt.wikipedia.org/wiki/SOAP  
https://pt.wikipedia.org/wiki/Chamada_de_procedimento_remoto  
https://pt.wikipedia.org/wiki/Peer-to-peer  




