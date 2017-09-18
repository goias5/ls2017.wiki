a) - 297  
b) - 7  
c)
Kubernetes  
Kubernetes é uma plataforma de código aberto designada para automatizar implantação, escalamento, e operar containers de aplicações. Containers são aplicações que, em seu código já vem como todas as bibliotecas e tudo mais que ela precisa para ser utilizada, desta forma evitando que o sistema operacional tenha que preparar bibliotecas previamente, atualizar certos recursos necessários, etc. Kubernetes é a ferramenta mais popular de administração de containers.
  
Tigera  
 Tigera entrega uma abordagem para aplicações modernas em nuvem. Quando é necessário construir sua aplicação como uma rede distribuída altamente dinâmica, essa arquitetura nativa de nuvem conduz a um crescimento exponencial na conectividade, apresentando novos desafios para desenvolvedores e times operacionais. Tigera entrega software essencial e de experiência para ajudar nesta parte, de navegar na nuvem.
 Tigera é um serviço de conectividade para aplicações de nuvens. Diz monitorar, diagnosticar e reparar a conectividade da aplicação, assim como garantir eficiência e segurança. Utiliza Kubernetes.  

NetFlix Ribbon  
 Netflix Ribbon é uma biblioteca em nuvem de comunicação inter processos. Provê algoritmos de balanceamento do lado do cliente. Além disso, provê integração de descoberta de serviços, tolerância a falhas e regras de configuração de balanceamento de carga. Serve para balancear a carga entre mais de um servidor.  

Concourse CI  
 Esta ferramenta serve para facilitar a integração contínua, ou seja, conforme o produto de software vai sendo desenvolvido, este vai sendo atualizado e integrado constantemente, o tempo todo.  

Chef  
 Esta empresa oferece ferramentas para o caso de quando você tem várias máquinas a serem gerenciados, gerenciá-las a partir de uma interface amigável . Pode-se então configurar as máquinas e deixá-las no mesmo estado, com os mesmos softwares instalados e na mesma versão, tudo automatizado.  

BigChainDB  
 É um banco de dados descentralizado, distribuído, que através de uma série de inovações adiciona características de cadeia de blocos, que é um controle descentralizado, imutabilidade, e criação e movimento de ativos digitais. Ele herda características de bancos de dados modernos e distribuídos, que são escalamento linear na taxa de transferência e capacidade com o número de nodos, uma linguagem de consulta NoSQL completa, consultas eficientes, e permissões. Sendo construída num banco de dados distribuído existente, também herda código rígido proveniente de empresas para a maioria da sua base de código.  

rkt-CNCF project  
 Uma aplicação naturalmente empacotada, pronunciada rocket (foguete), é uma interface de linha de comando para rodar aplicações empacotadas no Linux. Uma aplicação empacotada, é um modo de empacotar e executar processos em um sistema computacional que isolam a aplicação do sistema operacional subjacente, trazendo suas próprias cópias das bibliotecas utilizadas, o código da aplicação e tudo mais necessário, e não divide estes pacotes com o sistema operacional. São úteis porque eles colocam os desenvolvedores em controle completa das exatas versões de dependências de software para suas aplicações. Isso reduz surpresas que podem surgir por discrepâncias entre diferentes ambientes (como desenvolvimento, teste e produção), ao mesmo tempo libertando o sistema operacional subjacente de se preocupar com o despache de softwares específicos para as aplicações rodarem. Essa dissociação de preocupações aumenta a habilidade para o sistema operacional e a aplicação ser servida de atualizações, inclusive atualizações de segurança. Por estas razões containers fazem a aplicação ser empacotada uma vez, e rodar no ambiente de escolha. Portanto seguindo estes princípios, o rkt é feito para ser seguro, composto, e baseada em padrões. É naturalmente empacotado, pois sua unidade básica de execução é um recipiente, conectando  recursos e aplicações do usuário num ambiente auto-contido. Foi desenvolvido com o princípio de "segurança por padrão", e inclui um número de características de segurança importantes como suporte para SELinux (Security Enhanced Linux), mediçao de TPM (technical performance measurement, medição de performance técnica), e execução de aplicações empacotadas em máquinas virtuais isoladas por hardware. Ele foi designado pra integrações de primeira classe com init systems como systemd, upstart, e ferramentas de grupo de instrumentação como Kubernetes e Nomad, e suporta mecanismos de execução trocáveis. Implementa a especificação appc (application container specification, que é um padrão para aplicações empacotadas, bem especificado, e uma comunidade desenvolvida para a especificação de aplicações empacotadas). O rkt também pode rodar imagens Docker (que possuem camadas intermediárias que aumenta a reusabilidade, diminuem o uso de disco, e aumentam a velocidade do construtor de carregamento permitindo cada passo ser ocultado. Essas camadas intermediárias não são mostradas por padrão. O tamanho é o espaço cumulativo pego pela sua imagem e todas suas imagens pais. Isso também é o espaço de disco usado pelos conteúdos do arquivor Tar criado quando seu carregador salva uma imagem) e OCI (Open Container Initiative, num alto nível o manifesto da imagem contém metadados sobre os conteúdos e dependências da imagem incluindo identidade de counteúdos endereçáveis para um ou mais arquivos de camadas de conjunto de mudanças de sistemas de arquivos que serão desenpacotados para fazer o sistema de arquivos executável final. É um padrão, cuja configuração da imagem inclui informação como argumentos da aplicação, ambientes, entre outros. O índice da imagem é um manifesto de alto nível que aponta para uma lista de manifestos e descritores. Tipicamente, esses manifestos podem prover diferentes implementações para a imagem, possivelmente variando de plataforma pra plataforma ou outros atributos.). Um amplo suporte nativo para imagens no padrão OCI e tempos de execução está em desenvolvimento.  







