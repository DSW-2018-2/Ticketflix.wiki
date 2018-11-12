# 1: Padrões de Projeto

## Histórico de Revisão

| Data | Versão | Descrição | Autores |
| ---  |  ---   |  ---  |  ---  |
|10/11/2018 | 0.1.1 | Adicionando a justificativa dos padrões de projeto (Strategy, Template Method e Facade) utilizados | Maria Luiza |
|11/11/2018 | 0.1.2 | Adicionando a justificativa dos padrões de projeto (Decorator e Adapter) | Mariana e João Pedro Sconetto |
|11/11/2018 | 0.1.3 | Adicionando GRAPS no tópico | Mariana e João Pedro Sconetto |

## 1.1 Padrões de Projeto

| Padrão GOFs | Forma Aplicada | Classe Aplicada 
| ---  |  ---   |  ---  |
| Decorator | O padrão decorator foi aplicado na model SPECTACLE onde o mesmo atua como o componente base e ele pode ser decorador com as especializações de filme, peça e show. Logo em futurar evoluções do produto, basta criar uma nova classe que implemente o decorator e será possível ter uma nova decoração para espetáculo. | SPECTACLE(Como a classe concreta do componente), SPECTACLEDECORATOR(Classe abstrata para as classes decoradoras), SPECTACLECOMPONENT(Classe abstrata base para o espetáculo), SHOW, PLAY, MOVIE(Como classes decoradoras)  
| Strategy | O padrão Strategy foi aplicado na classe Payment onde a mesma atua como uma estratégia para o pagamento da compra, onde pode-se optar por pagamento em cartão de crédito (classe CreditCard) ou por pagamento em boleto (classe PaymentSlip). Portanto, a extensibilidade no quesito de pagamento encontra-se nas estratégias aplicadas ao pagamento. | PAYMENT (Classe representada pelo Contexto), <br/> CREDITCARD (Classe concreta da Estratégia), <br/> PAYMENTSLIP (Classe concreta da Estratégia).   
| Template Method | O padrão Template Method foi aplicado na classe Payment onde a mesma possui uma ordem para realizar o pagamento, contendo assim um método template. | PAYMENT (Classe que contém o método template)
| Facade | O padrão Facade foi aplicado na classe Cart onde a mesma atua como uma fachada entre os itens a serem colocados no carrinho, ou seja, as classes BomboniereProduct e Ticket, e a classe Purchase. | CART (Classe Facade), <br/> BOMBONIEREPRODUCT (Classe concreta), <br/> TICKET (Classe concreta), <br /> PURCHASE (Classe concreta).
| Adapter | O padrão Adapter foi aplicado na classe AccountAdapter e SocialAccountAdapter para facilitar na hora de acessar o Ticketflix. O Ticketflix identifica como o usuário deseja acessar o sistema e se adapta a ele. | ACCOUNTADAPTER e SOCIALACCOUNTADAPTER

## 1.2 GRASP 


