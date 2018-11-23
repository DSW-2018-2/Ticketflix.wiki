## Histórico de Revisão

| Data | Versão | Descrição | Autores |
| ---  |  ---   |  ---  |  ---  |
|10/11/2018 | 0.1.1 | Adicionando a justificativa dos padrões de projeto (Strategy, Template Method e Facade) utilizados | Maria Luiza |
|11/11/2018 | 0.1.2 | Adicionando a justificativa dos padrões de projeto (Decorator e Facade) | Mariana e João Pedro Sconetto |
|13/11/2018 | 0.1.3 | Adicionando justificativa do padrão de projeto (composite) e identificação inicial de GRASPS | Adrianne Alves |
|19/11/2018 | 0.1.4 | Adicionando a imagem do diagrama de classe (focado nos projetos) | Mariana Mendes |
|19/11/2018 | 0.1.5 | Adicionando imagens dos padrões | Maria Luiza |
|20/11/2018 | 0.1.6 | Adicionando justificativa dos padrão de projeto (observer), adição da justificativa dos padrões composite e observer | Maria Luiza |
|22/11/2018 | 0.1.7 | Adicionando justificativa dos padrão de projeto do Decorator | Mariana Mendes e João Pedro Sconetto |
|22/11/2018 | 0.1.8 | Modificando o padrão Facade para o Mediator | Maria Luiza |
|22/11/2018 | 0.1.9 | Adicionando a metodologia | Adrianne Alves |
|23/11/2018 | 0.2.0 | Modificando estrutura do documento e os diagramas do Mediator, Composite, Strategy e Template Method | Natália Rodrigues |
|23/11/2018 | 0.2.1 | Modificando o diagrama do padrão Observer, acrescentando alguns aspectos da aplicação do composite e adicionando o tópico de observações | Natália Rodrigues |

## Índice Analítico 
1. [Metodologia](#metodologia)
2. [Padrões de Projeto](#padroes)<br>
  2.1 [Padrões aplicados](#aplicados)<br>
     2.1.1 [Decorator](#decorator) <br>
     2.1.2 [Strategy e Template Method](#strategy)<br>
     2.1.3 [Mediator](#mediator)<br>
     2.1.4 [Composite](#composite)<br>
     2.1.5 [Observer](#observer)<br>
     2.1.6 [Facade](#facade)<br>
  2.2 [Diagrama de classe](#diagrama)<br>
  2.3 [Observações](#observacoes)
3. [GRASPS](#grasps)
4. [Referências](#referencia)

## 1. Metodologia <a name="metodologia"></a>

O levantamento dos padrões de projeto se deu da seguinte maneira: Primeiramente, durante a dinâmica destinada a isso, os integrantes **Adrianne e Maria Luiza** identificaram os primeiros padrões, conforme os estudos realizados para a prova da disciplina. O resultado disso foram os padrões template method, strategy, o decorator e o facade. Após essa fase, durante a refatoração do diagrama de classes, foi realizada a representação dos padrões neste, por meio do qual a **Natália** identificou o composite e o **João Pereira**, o observer. Tendo esses dados em mãos, os padrões foram revisados por **todos os membros**, havendo mudanças durante a implementação, como expresso pela relação de padrões de fato implementados.

Se tratando da implementação, o passo final consistiu em demonstrar a relação direta com as classe no código e posteriormente com o diagrama de classes, indicando a rastreabilidade. Por fim, foram levantados os grasps identificados com o uso dos padrões.

## 2. Padrões de Projeto <a name="padroes"></a>

O conceito de padrões de projeto diz respeito a princípios e soluções usadas durante a criação do software, codificados em um formato estruturado, de maneira a descrever o problema e a solução adotada para resolvê-lo. Os padrões de projeto abordados durante a disciplina foram os GOF's, então os padrões observados estão dentre estes. De maneira geral, o conceito principal de um padrão de projeto é o fato de consistir em uma solução já testada e bem estabelecida para resolver um determinado contexto.

## 2.1 Padrões aplicados <a name="aplicados"></a>

### 2.1.1 Decorator<a name = "decorator"></a>
![Decorator](https://uploaddeimagens.com.br/images/001/734/825/original/Decorator.png?1542641075)

#### Forma Aplicada
O padrão decorator foi aplicado na model SPECTACLE onde o mesmo atua como o componente base e ele pode ser decorador com as especializações de filme, peça e show. Logo em futurar evoluções do produto, basta criar uma nova classe que implemente o decorator e será possível ter uma nova decoração para espetáculo. 

#### Classes Aplicadas
* SPECTACLE: Como a classe concreta do componente
* SPECTACLEDECORATOR: Classe abstrata para as classes decoradoras
* SPECTACLECOMPONENT: Classe abstrata base para o espetáculo
* SHOW, PLAY, MOVIE: Como classes decoradoras

#### Justificativa de Adaptação
Foi feita uma adaptação no Decorator, devido a limitação da tecnologia utilizada. Tivemos que adaptar as classes abstratas e foi preciso fazer uma composição por meio de uma chave estrangeira nos objetos decoradores.

### 2.1.2 Strategy e Template Method<a name = "strategy"></a>
![Strategy](http://uploaddeimagens.com.br/images/001/741/431/original/Padr%C3%B5es_Diagrama_de_classe-Page-1.png?1542943958)

### Strategy
#### Forma Aplicada
O padrão Strategy foi aplicado na classe Payment onde a mesma atua como uma estratégia para o pagamento da compra, onde pode-se optar por pagamento em cartão de crédito (classe CreditCard) ou por pagamento em boleto (classe PaymentSlip). Portanto, a extensibilidade no quesito de pagamento encontra-se nas estratégias aplicadas ao pagamento.

#### Classes Aplicadas
* PAYMENT: Classe representada pelo Contexto
* CREDITCARD: Classe concreta da Estratégia
* PAYMENTSLIP: Classe concreta da Estratégia

### Template Method
#### Forma Aplicada
O padrão Template Method foi aplicado na classe Payment onde a mesma possui uma ordem para realizar o pagamento, contendo assim um método template.

#### Classes Aplicadas
* PAYMENT: Classe que contém o método template

### 2.1.3 Mediator <a name = "mediator"></a>
![Mediator](http://uploaddeimagens.com.br/images/001/741/428/original/Padr%C3%B5es_Diagrama_de_classe-Page-2.png?1542943706)

#### Forma Aplicada
O padrão Mediator foi aplicado na classe Cart onde a mesma atua como um mediador entre os itens a serem colocados no carrinho, ou seja, as classes BomboniereProduct e Ticket, e a classe Purchase. 

#### Classes Aplicadas
* CART: Classe Mediator
* BOMBONIEREPRODUCT: Classe concreta
* TICKET: Classe concreta
* PURCHASE: Classe concreta

### 2.1.4 Composite <a name = "composite"></a>
![Composite ](http://uploaddeimagens.com.br/images/001/741/429/original/Padr%C3%B5es_Diagrama_de_classe-Page-2_%281%29.png?1542943832)

#### Forma Aplicada
O padrão composite foi aplicado nas classes Product e Combo, uma vez que um combo pode ser composto por vários produtos e ele por si só é também um produto. Em respeito ao padrão, foi criada uma classe abstrata PRODUCTCOMPONENT que seta os atributos comuns às duas classes, levando em conta que o Combo é também um produto.

#### Classes Aplicadas
* PRODUCTCOMPONENT: Classe Component
* PRODUCT: Classe Leaf
* COMBO: Classe Composite

#### Justificativa de Adaptação
Foi realizado uma adaptação no Composite, devido a limitação da tecnologia utilizada que não aceita um relacionamento com a classe abstrata, então a composição foi realizada com a própria leaf.

### 2.1.5 Observer <a name = "observer"></a>
![Observer](http://uploaddeimagens.com.br/images/001/741/461/original/Padr%C3%B5es_Diagrama_de_classe-Page-2_%282%29.png?1542948029)

#### Forma Aplicada
O padrão Observer foi aplicado nas classes de Purchase e de Payment, onde a classe Payment é o observador, a qual notifica a classe Purchase quando há algum pagamento realizado, para que a compra seja de fato realizada.

#### Classes Aplicadas
* PURCHASE: Subject
* PAYMENT: Observer

#### Justificativa de Adaptação
Foi feita uma adaptação no Observer, pois a classe PAYMENT fica observando a própria classe para notificar a PURCHASE quando o pagamento for realizado, para que ela atualize o status de pagamento e de fato finalize a compra.

### 2.1.6 Facade <a name = "facade"></a>

#### Forma Aplicada
O django utiliza de roteamento de urls centralizados em uma fachada no arquivo urls.py (uma facade por app e uma geral do projeto). As requisições são centralizadas pelo servidor Django que chama a classe view mapeada para o padrão de URL.

#### Classes Aplicadas
Arquivos urls.py.

## 2.2 Diagrama de classe <a name = "diagrama"></a>
![Diagrama](https://uploaddeimagens.com.br/images/001/734/886/original/Padr%C3%B5es_Diagrama_de_classe.png?1542642461)
[Ampliar a imagem](https://uploaddeimagens.com.br/images/001/734/886/original/Padr%C3%B5es_Diagrama_de_classe.png?1542642461)

## 2.3 Observações <a name = "observacoes"></a>
Alguns métodos existentes nos diagramas puros de cada padrão deixaram de existir nos diagramas e classes dos padrões aqui aplicados por conta da tecnologia utilizada, uma vez que o Django é baseado no padrão arquitetural <i>MVC</i>, que utiliza o estilo <i>N-Camadas</i> e faz com que a lógica de processamento de requisições, tal como a definição dos métodos responsáveis por determinados comportamentos dos objetos no sistema, seja realizada em classes e rotinas diferentes daquelas que modelam os objetos.

## 3. GRASP 

| GRASP|  Descrição | Identificador |
| ---  |  ---   | ---- |
| Polimorfismo | Uso de relações de classes pais e filhas com reaproveitamento por semelhança | Ex: Views que sobrescreve os métodos post, success_url, etc |
| Especialista | Destinar a responsabilidade de realizar alguma ação no sistema para a melhor classe voltada para isso | Ex: Atração que possui apenas a responsabilidade de gerenciar uma atração. |
| Alta coesão | Destinar responsabilidade única para cada classe e realizar isso de maneira satisfatória. |  Ex: Classe de pagamento, pois possui responsabilidade única de realizar métodos relacionados à finalização do pagamento |

## 4. Referências <a name="referencias"></a>

* [1] SERRANO, Milene. Arquitetura e Desenho de Software - Aula 10 - Base- Parte 1. 2018. 36 slides. Material apresentado na disciplina de Arquitetura e Desenho de Software no curso de Engenharia de Software da UnB, FGA.
