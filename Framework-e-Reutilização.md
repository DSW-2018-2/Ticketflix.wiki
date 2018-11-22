## Histórico de Revisão

|Autores | Data | Versão | Descrição | 
| ---  |  ---   |  ---  |  ---  |
| Mariana | 19/11/2018 | Criação do Documento, introdução  | 0.1 | 
| Adrianne Alves | 20/11/2018 | Complemento da introdução, adição dos frameworks utilizados e início da justificativa | 0.2 | 
| Andrew Lucas | 22/11/2018 | Complemento de frameworks utilizados  | 0.3 | 

## Índice Analítico 
  - 1 [Introdução](#introducao)
  - 2 [Framework no TicketFlix](#tipo)
    - 2.1 [Frameworks utilizados](#frameworks)
      - 2.1.1 [Justificativa](#justificativa)
        - 2.1.1.1 [Reutilização de Requisitos](#requisitos)
        - 2.1.1.2 [Reutilização de Serviços](#servicos)
    - 2.2 [Possíveis implementações](#implementacoes)
  - 3 [Reutilização na TicketFlix](#reuso)

## 1. Introdução <a name = "introducao"></a> 

Analisando as diversas funcionalidades presentes no Ticktetflix, foi possível mapeá-las como soluções para conjuntos de problemas comuns à construção de aplicações, no que diz respeito à informatização do setor de compras de ingressos online. Isso devido à natureza da aplicação como um web service de e-commerce adaptável para diferentes contextos. Nos tópicos seguintes, serão abordadas a justificativa para o tipo de Framework adotado, suas particularidades, níveis de reutilização, desenvolvimento e utilidades, mas além disso, serão explicitadas possíveis implementações de frameworks a partir da própria aplicação, além de aspectos gerais de reutilização presentes a partir do código desenvolvido.

## 2. Framework no TicketFlix <a name = "tipo"></a>

O framework é uma aplicação parcial, quase completa, que reúne a funcionalidade comum a várias aplicações, dessa maneira, é normal e esperado que as aplicações pertençam a um mesmo domínio de problema. Sua composição consiste em um conjunto de classes que juntas decompõe o problema e cumprem responsabilidades específicas do contexto. Entretanto, esse conjunto deve ser flexível/extensível, pois visa possibilitar a construção de diversas aplicações mas com esforço mínimo, de maneira que seja necessário apenas especificar o que for particular dessa solução.

É preciso considerar ainda que o princípio do framework parte da reutilização, assim, precisa ser bem documentado e de fácil utilização e funções abstratas a serem completadas. Além disso, é preciso que ele por si só garanta que o desenvolvedor não o corrompa ou desestruture o seu funcionamento, apresentando ao mesmo tempo completude para o problema/contexto que deseja oferecer suporte.

## 2.1 Frameworks utilizados <a name = "frameworks"></a>

No que diz respeito à TicketFlix, como aplicação, foram utilizados basicamente dois frameworks: O Django, um framework de alto nível para python e o materialize, um framework para css responsivo. Um ponto importante a ser salientado é que o Django se comporta basicamente como um framework caixa cinza, em que é possível consumir partes de programação já prontas, como por exemplo, funções utilizadas para renderização de templates (black-box). Ao mesmo tempo, é possível consumir hots pots ou ponto mais flexíveis que permitem uma espécie de personalização para a sua aplicação, como por exemplo, o uso de view genéricas que são herdadas do django e alteradas de acordo com a necessidade (white-box). Alguns desses aspectos são explicitados na [boa documentação](https://docs.djangoproject.com/en/2.1/misc/design-philosophies/) disponibilizada.

Mas além dos frameworks utilizados no desenvolvimento do TicketFlix, é preciso atentar também com o potencial da aplicação para ser utilizado como um framework dentro do domínio de atrações e eventos. Como será tratado nos tópicos subsequentes.

### 2.1.1 Justificativa <a name = "justificativa"></a>

É interessante observar inclusive que o próprio framework selecionado proporciona uma solução dentro do domínio de desenvolvimento com a linguagem python, e essas soluções são fundamentadas em boas práticas, como por exemplo o grasp baixo acomplamento e alta coesão, por trás das suas várias camadas.

<-- Justificativa de uso? -->

### 2.1.1.1 Reutilização de Requisitos  <a name = "requisitos"></a>

### 2.1.1.2 Reutilização de Serviços <a name = "servicos"></a>
