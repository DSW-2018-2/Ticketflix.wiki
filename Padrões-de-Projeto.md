# 1: Padrões de Projeto

## Histórico de Revisão

| Data | Versão | Descrição | Autores |
| ---  |  ---   |  ---  |  ---  |
|10/11/2018 | 0.1.1 | Adicionando a justificativa dos padrões de projeto (Strategy, Template Method e Facade) utilizados | Maria Luiza |
|11/11/2018 | 0.1.2 | Adicionando a justificativa dos padrões de projeto (Decorator e Adapter) | Mariana e João Pedro Sconetto |
|13/11/2018 | 0.1.3 | Adicionando justificativa do padrão de projeto (composite) e identificação inicial de GRASPS | Adrianne Alves |
|19/11/2018 | 0.1.4 | Adicionando a imagem do diagrama de classe (focado nos projetos) | Mariana Mendes |
|19/11/2018 | 0.1.5 | Adicionando imagens dos padrões | Maria Luiza |
|20/11/2018 | 0.1.6 | Adicionando justificativa dos padrão de projeto (observer), adição da justificativa dos padrões composite e observer | Maria Luiza |
|22/11/2018 | 0.1.7 | Adicionando justificativa dos padrão de projeto do Decorator | Mariana Mendes e João Pedro Sconetto |

## 1.1 Padrões de Projeto

| Padrão GOFs | Forma Aplicada | Classe Aplicada | Justificativa de adaptação 
| ---  |  ---   |  ---  | --- |
| [Decorator](#decorator) | O padrão decorator foi aplicado na model SPECTACLE onde o mesmo atua como o componente base e ele pode ser decorador com as especializações de filme, peça e show. Logo em futurar evoluções do produto, basta criar uma nova classe que implemente o decorator e será possível ter uma nova decoração para espetáculo. | SPECTACLE(Como a classe concreta do componente), SPECTACLEDECORATOR(Classe abstrata para as classes decoradoras), SPECTACLECOMPONENT(Classe abstrata base para o espetáculo), SHOW, PLAY, MOVIE(Como classes decoradoras)  | Foi feita uma adaptação no Decorator, devido a limitação da tecnologia utilizada. Tivemos que adaptar as classes abstratas e foi preciso fazer uma composição por meio de uma chave estrangeira nos objetos decoradores. |
| [Strategy](#strategy) | O padrão Strategy foi aplicado na classe Payment onde a mesma atua como uma estratégia para o pagamento da compra, onde pode-se optar por pagamento em cartão de crédito (classe CreditCard) ou por pagamento em boleto (classe PaymentSlip). Portanto, a extensibilidade no quesito de pagamento encontra-se nas estratégias aplicadas ao pagamento. | PAYMENT (Classe representada pelo Contexto), <br/> CREDITCARD (Classe concreta da Estratégia), <br/> PAYMENTSLIP (Classe concreta da Estratégia).   
| [Template Method](#strategy) | O padrão Template Method foi aplicado na classe Payment onde a mesma possui uma ordem para realizar o pagamento, contendo assim um método template. | PAYMENT (Classe que contém o método template)
| [Facade](#facade) | O padrão Facade foi aplicado na classe Cart onde a mesma atua como uma fachada entre os itens a serem colocados no carrinho, ou seja, as classes BomboniereProduct e Ticket, e a classe Purchase. | CART (Classe Facade), <br/> BOMBONIEREPRODUCT (Classe concreta), <br/> TICKET (Classe concreta), <br /> PURCHASE (Classe concreta).
| Adapter | O padrão Adapter foi aplicado na classe AccountAdapter e SocialAccountAdapter para facilitar na hora de acessar o Ticketflix. O Ticketflix identifica como o usuário deseja acessar o sistema e se adapta a ele. | ACCOUNTADAPTER e SOCIALACCOUNTADAPTER
| [Composite](#composite) | O padrão composite foi aplicado nas classes Product e Combo, uma vez que um combo pode ser composto por vários produtos e ele por si só é também um produto.| A classe PRODUCT como leaf e a classe COMBO como composite. | Foi realizado uma adaptação no Composite, devido a limitação da tecnologia utilizada que não aceita um relacionamento com a classe abstrata, então a composição foi realizada com a própria leaf
| Facade | O django utiliza de roteamento de urls centralizados em uma fachada no arquivo urls.py (uma facade por app e uma geral do projeto). As requisições são centralizadas pelo servidor Django que chama a classe view mapeada para o padrão de URL. | Arquivos urls.py |
| [Observer](#observer) | O padrão Observer foi aplicado nas classes de Purchase e de Payment, onde a classe Payment é o observador, a qual notifica a classe Purchase quando há algum pagamento realizado, para que a compra seja de fato realizada.  | PURCHASE (Subject) e <br /> PAYMENT(Observer) | Foi feita uma adaptação no Observer, pois a classe PAYMENT fica observando a própria classe para notificar a PURCHASE quando o pagamento for realizado, para que ela atualize o status de pagamento e de fato finalize a compra

## 1.1.1 Decorator<a name = "decorator"></a>
![Decorator](https://uploaddeimagens.com.br/images/001/734/825/original/Decorator.png?1542641075)

## 1.1.2 Strategy e Template Method<a name = "strategy"></a>
![Strategy](https://uploaddeimagens.com.br/images/001/734/840/original/strategy.png?1542641522)

## 1.1.3 Facade <a name = "facade"></a>
![Facade](https://uploaddeimagens.com.br/images/001/734/860/original/Facade.png?1542642009)

## 1.1.4 Composite <a name = "composite"></a>
![Composite ](https://uploaddeimagens.com.br/images/001/734/873/original/composite.png?1542642307)

## 1.1.5 Observer <a name = "observer"></a>
![Observer](https://uploaddeimagens.com.br/images/001/737/960/original/observer.png?1542759248)

## 1.1.6 Diagrama de classe
![Diagrama](https://uploaddeimagens.com.br/images/001/734/886/original/Padr%C3%B5es_Diagrama_de_classe.png?1542642461)

## 1.2 GRASP 

*Conectar com o que foi feito no projeto

| GRASP|  Descrição |  
| ---  |  ---   |
| Polimorfismo | Uso de relações de classes pais e filhas com reaproveitamento por semelhança | 
| Especialista | Destinar a responsabilidade de realizar alguma ação no sistema para a melhor classe voltada para isso |   
| Alta coesão | Destinar responsabilidade única para cada classe e realizar isso de maneira satisfatória. | 
