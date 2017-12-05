1 - Pipeline as code
Ao sugerir pipeline como código, que deve ser adotado, está sendo sugerido que as conexões entre processamentos de dados conectados em série, em que a saída de uma conexão é a entrada da outra, devam ser feitas em código separado. Isto não quer dizer necessariamente uma outra linguagem de programação só para isto, embora existam linguagens imperativas de propósito geral que fazem este trabalho de configuração, e que podem ser usadas. Porém a adoção sugerida é de criar um código separado como arquivo de configuração da pipeline no seu repositório. Desta forma, há uma separação e identificação clara do código da pipeline da sua aplicação.  

https://www.gocd.org/2017/05/02/what-does-pipelines-as-code-really-mean.html  

15 - Ao sugerir a adoção de uma equipe de engenheiros de produto de plataforma, será uma equipe que irá cuidar especificamente da plataforma. Com a adoção das novas arquiteturas em nuvem, e em equipes grandes, se torna necessário e proveitoso ter uma equipe para cuidar somente da plataforma, facilitando o trabalho para o restante da equipe, que não irá precisar se importar com a plataforma, que se torna abstraída e preparada pra operação pela equipe de plataforma. Não é necessário separar a equipe de plataforma do restante da equipe no entanto, pode-se ter múltiplas responsabilidades delegadas. 
 
https://blog.wikimedia.org/2011/08/17/what-is-platform-engineering/  
https://medium.com/adobe-io/why-do-organizations-need-a-platform-team-910d79893e0a  

19 - Ao sugerir que seja evitado o REST anêmico, se trata de evitar uma arquitetura REST (Representational State Transfer) fraca, não de se evitar a arquitetura REST. REST é uma alternativa para SOAP (Simple Object Acess Protocol).  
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
No Rest anêmico, é comum utilizar um anti-padrão contrário ao design orientado à objetos. Dados e processos são combinados. É basicamente um estilo procedural. Geralmente existem objetos, nomeados com substantivos no espaço de domínio, e estes objetos quase nunca tem algum comportamento, embora estes objetos estão conectados com relações ricas e estruturas que o modelo de domínio realmente tem. São tratados como objetos, porém são objetos anêmicos, sem um comportamento definido. O problema primário que se vê como resultado disso é uma dificuldade de mapear os objetos para um banco de dados. Colocar o comportamento dos objetos em serviços também acaba resultando em scripts de transação, e assim se perde todas as vantagens da utilização deste modelo de domínio.  
Colocar o comportamento em objetos de domínio não contradiz a abordagem sólida de utilizar camadas para separar o domínio lógico de coisas como persistência e responsabilidades de apresentação da aplicação. A lógica que deveria estar em um objeto de domínio é lógica de domínio, ou seja, validações, cálculos, regras de negócio.  
Uma causa de confusão é que muitos especialistas em orientação a objetos recomendam uma camada de procedimentos, ou seja, uma camada de serviços, no topo de um modelo de domínio. Mas isso não significa que o modelo de domínio deve então ficar livre de funções, sem comportamento. Pelo contrário, a camada de serviço deve interagir com um modelo de domínio rico e com objetos que possuem funções. A camada de serviço não deve conter nenhuma regra de negócio ou conhecimento de outras partes da aplicação, somente deve coordenar atividades e delegar trabalhos para colaboradores dos objetos de domínio na próxima camada abaixo. Não deve conter estados refletindo a situação do negócio, mas pode conter estados refletindo a situação e progresso das tarefas para o usuário da aplicação.  
Já a camada de domínio, é responsável por representar conceitos do negócio, informações sobre a situação do negócio, e regras de negócio. Estados que controlam a situação do negócio são controladas aqui, No entanto detalhes técnicos do armazenamento dos dados são delegados para a infraestrutura. Esta camada é o coração do software de negócio.
O erro mais comum, que gera esta arquitetura de REST anêmico, é esquecer de colocar o procedimento e comportamento no objeto, caindo então numa programação procedural. Se a lógica da aplicação está na camada de serviços, está errado.  
Portanto devemos evitar ao máximo a arquitetura de REST anêmico, e utilizar a arquitetura RESTful, o REST corretamente empregado.  

https://pt.wikipedia.org/wiki/REST  
https://www.service-architecture.com/articles/web-services/representational_state_transfer_rest.html  
https://pt.wikipedia.org/wiki/SOAP  
https://pt.wikipedia.org/wiki/Chamada_de_procedimento_remoto  
https://pt.wikipedia.org/wiki/Peer-to-peer  
https://www.martinfowler.com/bliki/AnemicDomainModel.html  

23 - Existe um alerta contra a geração de código baseada em especificação (spec-based codegen), que acontece quando os desenvolvedores geram código a partir de especificações de API escritas por exemplo em Swagger ou RAML. É mais recomendado utilizar clientes de API que usam o padrão de leitor tolerante. Uma biblioteca de API de cliente é uma biblioteca também chamada de "helper library", biblioteca de ajuda, pois a mesma provê código pronto para ajudar a aplicação a interagir com diversas APIs. Este código pronto já está na linguagem de programação que você utiliza, no caso tem APIs para várias linguagens, para fazerem a mesma coisa, mas uma em cada linguagem diferente. Pode ser que seja necessário criar a própria API em alguns casos, porém a Toughtworks alerta contra gerar código destas especificações de API Swagger ou RAML, que embora sejam muito úteis para o design de APIs e para extrair documentação das APIs, o código que você irá gerar poderá ser bem difícil de testar e manter.  

https://pt.wikipedia.org/wiki/Web_Services_Description_Language  
https://martinfowler.com/bliki/TolerantReader.html  
https://raml.org/  
https://www.thoughtworks.com/radar/tools/swagger  
https://ffeathers.wordpress.com/2015/10/25/what-is-an-api-client-library/  

29 - AWS Lambda está nas recomendações para se experimentar, em conjunto com as arquiteturas sem servidor, combinados com a Amazon API Gateway. É recomendado que ao escrever as funções lambda, para serem executadas no servidor da Amazon, que estas contenham o mínimo de código possível.  

http://docs.aws.amazon.com/lambda/latest/dg/get-started-create-function.html  
http://docs.aws.amazon.com/lambda/latest/dg/lambda-app.html  
http://docs.aws.amazon.com/lambda/latest/dg/API_CreateFunction.html  

33 - Amazon API Gateway é recomendado para se avaliar, em conjunto novamente com o AWS Lambda e as arquiteturas sem servidor. O Amazon API Gateway é um serviço totalmente gerenciado que permite que desenvolvedores criem, publiquem, mantenham, monitorem e protejam APIs em qualquer escala. É possível criar uma API que atue como porta de entrada para que aplicativos acessem dados, lógica de negócios ou funcionalidades a partir de serviços de back-end, como os próprios serviços da Amazon, seja numa arquitetura com servidor próprio ou sem servidor, embora a arquitetura sem servidor da Amazon utilize servidores da Amazon, porém de uma forma que são escalados os servidores necessários e também capacidade de armazenamento e processamento automaticamente, conforme a necessidade e o uso, e cobrado por isso. O Amazon API Gateway irá processar as chamadas de APIs da sua aplicação, provendo também gerenciamento do tráfego, autorização e controle de acesso, monitoramento, gerenciamento das versões das APIs. Não existe taxa mínima, só se paga por chamada de API recebida e por quantidade de dados de saída transferida.  
O time da toughtworks recomenda cuidado ao lidar com requisições HTTP/HTTPS utilizando o Amazon API Gateway, por motivos como a dificuldade em estabelecer o certificado de autenticação do cliente com o gateway. O conselho da Toughtworks é a utilização do Amazon API Gateway com o AWS Lambda, mas cuidado ao utilizar o Amazon API Gateway numa outra solução mais genérica.  

https://aws.amazon.com/pt/api-gateway/?sc_channel=PS&sc_campaign=acquisition_BR&sc_publisher=google&sc_medium=english_api_gateway_b&sc_content=api_gateway_e&sc_detail=amazon%20api%20gateway&sc_category=api_gateway&sc_segment=159751719525&sc_matchtype=e&sc_country=BR&s_kwcid=AL!4422!3!159751719525!e!!g!!amazon%20api%20gateway&ef_id=VUA-AgAAAeSbplnm:20171105200454:s  

34 - api.ai agora possui o nome de Dialogflow. É um recurso para construir conversas e gerenciar o fluxo de conversas com o usuário, de forma mais natural, podendo o usuário falar de forma natural, seja por texto ou voz. É utilizado aprendizado de máquina para entender o que os usuários estarão falando, provendo exemplos de entrada que o usuário poderá falar. Esse serviço é disponibilizado atualmente pelo Google gratuitamente. Existem alguns concorrentes como o wit.ai, que também serve para criar conversações mais naturais em aplicações diversas, processando linguagem natural, totalmente gratuito também, porém ele utiliza os dados de sua utilização para sua própria análise e melhoramento do produto. Existe também o Microsoft Bot Framework, porém em fase de pré-estréia atualmente. E também como opção para criação de interfaces conversacionais naturais existe o Amazon Lex, que como é um serviço gerenciado, fazendo o ajuste de escala automaticamente, é pago e o pagamento é feito conforme o uso. porém não há compromissos antecipados nem taxas mínimas.

https://dialogflow.com/  
https://www.thoughtworks.com/radar/platforms/wit-ai  
https://aws.amazon.com/pt/lex/  

36 - Existem serviços atualmente para compreensão de imagens baseado em nuvem, algo antes complexo e com um grau de dificuldade alto na ciência da computação. Estes serviços provêm acesso à capacidade de aprendizado de máquina.
Existe o Amazon Rekognition por exemplo, um serviço que serve para facilitar a análise de imagens em aplicações. É possível detectar objetos, cenas, faces, reconhecer celebridades, além de identificar conteúdo inadequado nas imagens. Pode-se também pesquisar e comparar faces. A API do Rekognition permite adicionar rapidamente às aplicações pesquisas visuais e classificação de imagens sofisticadas, baseadas em aprendizado profundo. Com o Amazon Rekognition, você paga apenas pelas imagens analisadas e pelos metadados de faces armazenados. Não há taxas mínimas nem compromissos antecipados.  

Existe também como opção a Microsoft Vision Computer API, que disponibiliza serviços cognitivos, possibilitando criar aplicações inteligentes com algoritmos avançados usando apenas algumas linhas de código. As APIs de serviços cognitivos podem ser usadas gratuitamente, porém para uso de longo prazo ou grandes cotas de uso, é necessário ter uma conta no Microsoft Azurem, e pode ser cobrado certas taxas conforme o uso, assim como no Rekognition. Essas APIs como serviços que estão disponibilizadas pela microsoft incluem, no campo de reconhecimento de imagens, API da pesquisa visual computacional, API de detecção facial, e API de detecção de emoções.  

E também, mais uma opção seria o Google Cloud Vision API, que rapidamente classifica as imagens em milhares de categorias, (por exemplo: "veleiro", "leão", "Torre Eiffel"), detecta objetos e rostos individuais e extrai palavras impressas contidas nas imagens. Analisa imagens enviadas na requisição, ou pode ser integrado com imagens armazenados no Google Cloud Storage. Também é um execelente serviço de reconhecimento de imagens.  

https://aws.amazon.com/pt/rekognition/  
https://azure.microsoft.com/pt-br/services/cognitive-services/computer-vision/  
https://cloud.google.com/vision/  

37 - Datastax Enterprise Graph é um servidor para seus dados em nuvem, foi construído baseado no Cassandra, um banco de dados não SQL, gratuito e de código aberto, que foi designado para lidar com grandes quantidades de volume de dados, espalhados por diversos servidores e centros de dados, de forma tolerante a falhas, com grande disponibilidade e escalabilidade. Com isso em mente, o Datastax é um banco de dados de grafos, poderoso o suficiente para lidar com conjuntos de dados massivos, além de prover ferramentas avançadas capazes de fazerem requisições para análises bem profundas. Pode lidar com bilhões de itens e suas relações divididas em centenas de máquinas que estão em múltiplos centros de dados, sem nenhuma falha.  
O Datastax Enterprise Graph é composto de vértices (objetos) e arestas (as relações entre objetos). Os vértices são designados para ter múltiplas arestas, tornando fácil o processo e tirando a necessidade de tabelas complexas. Possui um modelo de dados flexível, possibilitando adicionar relações de chave posteriormente. A linguagem de requisição utilizada é a de código aberto Gremlin. Geralmente requer 110x menos código que um banco de dados relacional tradicional necessitaria.  
O Apache TinkerPop/Gremlin é baseado em grafos, como dito anteriormente, e estes grafos são compostos de vértices, que são objetos, como uma pessoa por exemplo, podendo possuir atributos como nome, idade, etc, e as arestas, que são relações entre objetos, por exemplo a relação entre pessoa e computador, possuindo esta pessoa um determinado computador. Cada vértice pode ser conectado com outro, de acordo com uma aresta que em sua propriedade explica a relação.  
O Neo4J era a tecnologia anterior recomendada para adotar. Porém, segundo a Toughtworks, o Neo4J começou a mostrar certas limitações, porém ao utilizar o Datastax Enterprise Graph você perde as transações ACID (atômicas, consistentes, isoladas e duráveis) e a natureza do esquema livre em tempo de execução do Neo4J, porém ganhando acesso às tabelas Cassandra subjacentes, a integração com o Spark para cargas de trabalho analíticas, e claro a poderosa linguagem de requisição TinkerPop/Gremlin. Portanto atualmente a Toughtworks recomenda que seja avaliado o uso do Datastax Enterprise Graph.  

https://www.datastax.com/products/datastax-enterprise-graph  
https://www.thoughtworks.com/radar/platforms/neo4j  
http://tinkerpop.apache.org/  
https://en.wikipedia.org/wiki/Apache_Cassandra  
https://neo4j.com/product/?ref=hro  
https://pt.wikipedia.org/wiki/ACID  
https://neo4j.com/developer/cypher/?ref=product  

38 - Electron e recomendado para ser avaliado seu uso, pela Toughtworks. Serve para construir aplicativos multiplataformas utilizando JavaScript, HTML e CSS. É um projeto de código aberto, usa tecnologias como Chromium e Node.js. Os aplicativos multiplataforma são compatível com MAC, Windows e Linux. Serve para construir uma aplicação desktop, com as tecnologias de website (JavaScript, HTML e CSS). Aplicações famosas como o Discord foram construídas utilizando o Electron.  

https://electronjs.org/  

39 - Ethereum também recomendado para ser avaliado seu uso, é uma plataforma de aplicação blockchain, não universalmente popular entre os obstinados aficcionados por blockchains, mas está aparecendo em novas iniciativas. É construído numa linguagem de programação que permite que os desenvolvedores construam contratos inteligentes, que são movimentos algorítimicos do ether, a cryptomoeda do Ethereum. É uma plataforma descentralizada, aplicações rodam exatamente como programadas sem nenhuma possibilidade de tempo de inatividade, censura, fraude, ou interferência de terceiros. Essas aplicações rodam num blockchain construído de forma customizada, numa infraestrutura global dividida que pode mover valores e representar a posse da propriedade. Isto permite desenvolvedores criarem mercados, armazenar registros de débitos ou garantias, mover fundos de acordo com instruções dadas num passado distante, como em contratos futuros, e muitas outras coisas que não foram inventadas ainda, tudo sem um homem no meio ou um risco de contraparte.  
O projeto do Ethereum foi iniciado por fans em todo o mundo, sendo a partir daí auto-mantido por sua própria natureza descentralizada. Foi desenvolvido pela fundação Ethereum, uma iniciação Suíça e suspostamente sem fins lucrativos, com contribuições de grandes mentes de todo o globo.  
Em um blockchain, todas as transações são registradas, incluindo em seu registro a data, a hora, os participantes e a quantia da transação. Cada nó da rede, ou cada computador possui uma cópia completa dos registros.  
A carteira de Ethereum é um portão para aplicações descentralizadas, permite que você possua em segurança ether e outros crypto-ativos construídos no Ethereum, assim como escrever, implementar e usar contratos inteligentes.  
Em resposta a esta atividade dos blockchains, foi criado o R3CEV, um consórcio incluindo 70 das maiores instituições financeiras do mundo, e que está desenvolvendo o Corda, uma plataforma que está usando um blockchain "permitido". Os benefícios desse sistema de cryptomoeda seria uma performance drasticamente aumentada, segurança e supervisão do governo, assim como custos reduzidos, comparado com as variadas outras plataformas sem permissão. Muitos bancos engajados pelo medo de serem extintos, estão entrando na onda dos blockchains. E o sistema Corda vem para melhorar o esquema de transações entre os bancos, que agora irão se conectar ao sistema Corda, que divide uma plataforma de registros entre todos os bancos, ao contrário dos sistemas atuais tradicionais e ineficientes, onde os bancos devem trocar mensagens entre si, e fazer a reconciliação da veracidade da mensagem, resultando em transações mais lentas e ineficientes. O novo sistema Corda vem para trazer esta agilidade e confiabilidade, e concorrer com as outras moedas fora da supervisão do estado.  
Porém aparentemente, segundo alguns artigos, porquê atualmente existem apenas especulações e não há nada definido,

https://www.ethereum.org/  
https://dailyfintech.com/2016/11/28/why-the-r3cev-blockchain-consortium-is-splintering-what-that-signals/  
https://itnext.io/whats-up-with-r3cev-f2dfccffe5b9  
https://news.bitcoin.com/r3cev-corda-is-not-building-a-blockchain/  
https://pt.wikipedia.org/wiki/Blockchain  
https://pt.wikipedia.org/wiki/Banco_de_dados_distribu%C3%ADdos  
https://www.youtube.com/watch?v=90rmBzT8-J0  
http://computerworld.com.br/tudo-o-que-voce-queria-saber-sobre-blockchain-e-tinha-receio-de-perguntar  
http://www.proof.com.br/blog/blockchain/  
https://guiadobitcoin.com.br/entenda-o-que-sao-pools-de-mineracao-e-quais-sao-as-melhores/  
https://www.youtube.com/watch?v=PQQ0NpwqMlg&t=6s  
The Age of Cryptocurrency: How Bitcoin and Digital Money Are Challenging the Global Economic Order, by Paul Vigna  (Author),‎ Michael J. Casey  (Author)  
https://bitcoin.org/pt_BR/faq
http://rafael.adm.br/p/como-comprar-ether-a-moeda-do-ethereum-no-brasil