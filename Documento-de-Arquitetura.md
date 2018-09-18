
# Documento de Arquitetura

## Histórico de Revisão

| Data | Versão | Descrição | Autores |
| ---  |  ---   |  ---  |  ---  |
|05/09/2018|0.0.1|Criação do documento|Mariana Mendes|
|07/09/2018|0.0.2|Adição de tópicos iniciais|João Sconetto e Mariana Mendes|
|13/09/2018|0.0.3|Tópico visão geral: Diagrama de pacotes|João Sconetto e Mariana Mendes|
|14/09/2018 | 0.0.4 | Adição do diagrama de classes | Adrianne Alves, Andrew Lucas, Maria Luiza e Natália |
|15/09/2018 | 0.0.5 | Adição do diagrama NFR | Diego Barbosa e João Pereira |
|18/09/2018 | 0.0.6 | Adição do tópico 4 | Mariana de Souza Mendes |
|18/09/2018 | 0.0.7 | Descrição do diagrama de classes | Adrianne Alves |

## 1: Introdução

### 1.1	Finalidade

Este documento tem como finalidade apresentar uma visão geral da arquitetura que será usada no desenvolvimento do projeto e permitir um maior entendimento do sistema Ticketflix e de como ele irá se comportar e se comunicar com as outras aplicações que compõem o projeto. Com o maior detalhamento da arquitetura, espera-se deixar explícitas as decisões arquiteturais feitas pela equipe.

### 1.2	Escopo

Ticketflix será uma ferramenta desenvolvida voltada para empresas que fornecem serviços de shows, espetetáculos, apresentações, filmes e etc, onde será possível gerenciar a venda, reserva e demais serviços correlacionados a ingressos para tais atrações. Será levantado, também, a construção de um subsistema de gerenciamento de bomboniere/lanchonete para vendas de item de consumação para clientes. Este documento apresentará toda a parte arquitetural para a confecção do software Ticketflix, a fim de tornar claras as características arquiteturais do projeto.

### 1.3	Definições, acrônimos e abreviações

| Abreviação | Definição |
|--------|------|
|UnB|Universidade de Brasília|
|DSW|Desenho de Software|

## 2: Representação Arquitetural

## 3: Padrões de Desenho

## 4:  Requisitos e Restrições Arquiteturais

### 4.1 Ticketflix

| Requisito | Ferramenta/Solução |
|---|---|
|Linguagem| Python 3.6.4 |
|Framework| Django 2.0.3 |
|Plataforma| Web - Navegadores Google Chrome, Safari e Firefox |
|Segurança | O sistema terá informações pessoais dos pacientes que só poderão ser vistas pelo mesmo ou pelo(s) seu(s) respectivo(s) médico(s). Outros dados pessoais só poderão ser vistos pelo próprio usuário.
|Internacionalização (i18n)|	A aplicação terá suporte aos idiomas: Inglês e Português do Brasil (sendo esta a linguagem padrão).


## 5:	Visão Lógica

### 5.1	Visão Geral:  Pacotes e Camadas

O framework Django organiza os projetos em apps, que são pastas que contêm uma funcionalidade independente do restante da aplicação. Além disso, existem arquivos de configuração e arquivos estáticos globais. A figura a seguir mostra a organização de pastas de um app.

![Diagrama de Pacotes](https://uploaddeimagens.com.br/images/001/611/802/original/DiagramaPacotes.png?1536883982)

* **apps**: cada app tem uma pasta com as suas models, views, formulários, testes, templates e arquivos estáticos. Além disso, também há um arquivo URLs que será incluso no URLs global.

    - **migrations** : pasta com as migrações para o banco de dados.

    - **static** : pasta com arquivos CSS, JavaScript e imagens.

    - **tests** : arquivos de testes refente ao app.

    - **templates** : arquivos html do app.

    - **locale** : traduções referentes ao app.

    - **models** : arquivos de models do app.

    - **views** : arquivos de views do app.

    - **forms** : arquivos de formulários do app.

    - **admin** : arquivo de conexão do app com o admin.

    - **urls.py** : arquivo que mapeia as as views com templates de cada app

    - **\__init\__** : arquivo que transforma o app em um pacote python.

    - **apps** : mapeia a pasta que o contém como um app.

    - **utils** : arquivos de validação dos apps.


* **config** : pasta com as configurações do projeto Django.

    - **urls.py** : inclui todos os URLs.py dos apps.

    - **\__init\__** : arquivo que transforma as configurações em um pacote python.

    - **settings** : arquivos com as configurações básicas da aplicação.

    - **wsgi** : especificação para uma interface simples e universal entre servidores web e aplicações web.

- **manage.py** : arquivo criado automaticamente pelo Django para gerênciamento de comandos.

- **docs** : documentação da aplicação.

- **compose** : pasta com arquivos do docker.

- **utility** : arquivos para o auxílio na instalação do software.

- **requirements** : organiza todos os pacotes/componentes que a aplicação utiliza em arquivos.

### 5.2	Visão Geral:  Classes 

O diagrama de classes tem como principal propósito relacionar os tipos modelados no sistema.Geralmente, inclui classe, interface, tipo de dado, restrição de acesso e dependências. Dessa forma, consiste em um importante artefato da UML (Unified Modeling Language)para documentação das classes codificadas ou que serão codificadas em uma aplicação. 

O diagrama abaixo representa a arquitetura geral do Ticketflix : 

![](https://github.com/DSW-2018-2/Ticketflix/blob/develop/docs/diagrama-de-classe.png)

### 5.3	Visão Geral:  Requisitos não-funcionais

![](https://github.com/DSW-2018-2/Ticketflix/blob/develop/docs/diagrama-nfr.png)

## 6:	Visão de Implementação

## Referências

