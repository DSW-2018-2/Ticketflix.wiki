## Histórico de Revisão

|Autores | Data | Versão | Descrição | 
| ---  |  ---   |  ---  |  ---  |
| Mariana | 19/11/2018 | Criação do Documento e introdução  | 0.1 | 
| Adrianne Alves | 20/11/2018 | Complemento da introdução, adição dos frameworks utilizados e início da justificativa | 0.2 | 
| Andrew Lucas | 22/11/2018 | Finalizando documento de Framework e Reutilização | 0.3 | 
| Maria Luiza, Adrianne e Andrew | 22/11/2018 | Adicionando imagem do framework | 0.4 | 
| Mariana Mendes e João Pedro Sconetto | 22/11/2018 | Algumas pequenas correções | 0.5 | 
## Índice Analítico 
  - 1 [Introdução](#introducao)
  - 2 [Framework no TicketFlix](#tipo)
    - 2.1 [Frameworks utilizados](#frameworks)
      - 2.1.1 [Justificativa](#justificativa)
        - 2.1.1.1 [Reutilização](#reutilizacao)
    - 2.2 [Possíveis implementações](#implementacoes)
  - 3 [Reutilização na TicketFlix](#reuso)

## 1. Introdução <a name = "introducao"></a> 

Analisando as diversas funcionalidades presentes no Ticktetflix, foi possível mapeá-las como soluções para conjuntos de problemas comuns à construção de aplicações, no que diz respeito à informatização do setor de compras de ingressos online. Isso devido à natureza da aplicação como um web service de e-commerce adaptável para diferentes contextos. Nos tópicos seguintes, serão abordadas a justificativa para o tipo de Framework adotado, suas particularidades, níveis de reutilização, desenvolvimento e utilidades, mas além disso, serão explicitadas possíveis implementações de frameworks a partir da própria aplicação, além de aspectos gerais de reutilização presentes a partir do código desenvolvido.

## 2. Framework no TicketFlix <a name = "tipo"></a>

O framework é uma aplicação parcial, quase completa, que reúne a funcionalidade comum a várias aplicações, dessa maneira, é normal e esperado que as aplicações pertençam a um mesmo domínio de problema. Sua composição consiste em um conjunto de classes que juntas decompõe o problema e cumprem responsabilidades específicas do contexto. Entretanto, esse conjunto deve ser flexível/extensível, pois visa possibilitar a construção de diversas aplicações mas com esforço mínimo, de maneira que seja necessário apenas especificar o que for particular dessa solução.

É preciso considerar ainda que o princípio do framework parte da reutilização, assim, precisa ser bem documentado, de fácil utilização e funções abstratas a serem completadas. Além disso, é preciso que ele por si só garanta que o desenvolvedor não o corrompa ou desestruture o seu funcionamento, apresentando ao mesmo tempo completude para o problema/contexto que deseja oferecer suporte.

## 2.1 Frameworks utilizados <a name = "frameworks"></a>

No que diz respeito à TicketFlix, como aplicação, foram utilizados basicamente dois frameworks: O Django, um framework de alto nível para python e o materialize, um framework para css responsivo. Um ponto importante a ser salientado é que o Django se comporta basicamente como um framework caixa cinza, em que é possível consumir partes de programação já prontas, como por exemplo, funções utilizadas para renderização de templates (black-box). Ao mesmo tempo, é possível consumir hots pots ou ponto mais flexíveis que permitem uma espécie de personalização para a sua aplicação, como por exemplo, o uso de view genéricas que são herdadas do django e alteradas de acordo com a necessidade (white-box). Alguns desses aspectos são explicitados na [boa documentação](https://docs.djangoproject.com/en/2.1/misc/design-philosophies/) disponibilizada.

Mas além dos frameworks utilizados no desenvolvimento do TicketFlix, é preciso atentar também com o potencial da aplicação para ser utilizado como um framework dentro do domínio de atrações e eventos. Como será tratado nos tópicos subsequentes.

### 2.1.1 Justificativa <a name = "justificativa"></a>

É interessante observar inclusive que o próprio framework selecionado proporciona uma solução dentro do domínio de desenvolvimento com a linguagem python, e essas soluções são fundamentadas em boas práticas, como por exemplo os GRASPs baixo acoplamento e alta coesão, por trás das suas várias camadas.

A escolha do Django, foi baseada no fato de que boa parte da equipe já possuía alguma experiência com este framework, e que para os que nunca haviam usado, o Django apresenta uma baixa curva de aprendizagem. Além disso,
o Django possui uma ótima documentação e uma comunidade muito ativa, o que facilita o processo de aprendizagem.

### 2.1.1.1 Reutilização  <a name = "reutilizacao"></a>
Uma aplicação Django é apenas um pacote Python que é especificamente destinado para uso em um projeto Django.
Esse pacote pode usar convenções comuns do Django, tais como ter submódulos models, tests, urls, e views.
Assim quando desejar utilizar um módulo existente, basta importa-lo, diminuindo a duplicidade do código, e facilitando o desenvolvimento, pois é possível importar módulos de outros projetos. 

### 2.2  Possíveis implementações
A aplicação pode ser reutilizada para construção de sistemas que envolvam em seu contexto carrinho, compra, pagamento, espetáculo, sessão e ingresso. Pois devido aos padrões de projeto utilizados novos tipos de: espetáculo, pagamento e produtos, os quais podem ser facilmente acrescentados.

![Framework](https://uploaddeimagens.com.br/images/001/740/959/original/FrameworkPadr%C3%B5es_Diagrama_de_classe_%281%29.png?1542921676)
[Ampliar a imagem](https://uploaddeimagens.com.br/images/001/740/959/original/FrameworkPadr%C3%B5es_Diagrama_de_classe_%281%29.png?1542921676)

### 3. Reutilização na TicketFlix
Cada módulo da aplicação foi dividida em apps do Django, assim caso seja necessário reutilizar um desses módulos, basta importá-lo, ou caso seja em outro projeto basta copiar a pasta do app para a pasta do atual projeto. Como cada app é uma aplicação isolada, ele irá funcionar da mesma forma em qualquer projeto em que seja acoplado. Por exemplo caso, alguém queira utilizar o módulo de pagamento do ticketflix, basta copiar o app de pagamento e adaptar as formas de pagamento para o seu contexto.
