***

# Sobre o Projeto do API - 5º Semestre de DSM

<h3> Cliente: DomRock - [https://www.domrock.net/](https://www.domrock.net/) </h3>  
<h3> Contato: (informar contato do cliente ou professor responsável) </h3>

<br/>

## 1 Definição do Projeto

### 1.1 Desafio
Desenvolvimento de uma Plataforma Web/Móvel para **Ingestão, Processamento e Análise de Dados de Clientes**, com **chatbot baseado em LLM** e **geração automática de relatórios executivos**.

### 1.2 Descrição
Empresas que trabalham com clientes de grande porte e processos altamente customizados, como no caso de usinas siderúrgicas, lidam diariamente com grandes volumes de dados de **vendas, estoque e movimentações**.  
Esses dados geralmente são extraídos em **planilhas CSV**, mas sua análise manual gera atrasos, inconsistências e falta de padronização.

Pensando nisso, o objetivo do projeto é desenvolver uma plataforma capaz de:

- **Ingerir dados em CSV** fornecidos pelos clientes  
- **Tratar e armazenar os dados** em banco relacional/SQL e nuvem (AWS S3)  
- **Gerar relatórios executivos automáticos** (boletins de variação de clientes, produtos e vendas)  
- **Disponibilizar um chatbot conversacional (LLM)** para consultas em linguagem natural diretamente nos dados  
- **Oferecer acessibilidade multiplataforma (web e mobile)**  
- **Garantir segurança de acesso via login e autenticação com tokens**  

Com isso, o sistema **reduzirá gargalos operacionais**, **agilizará análises** e permitirá que **gestores tenham acesso rápido a informações estratégicas em tempo real**.

<br/>

## 2 Requisitos

### 2.1 Requisitos Funcionais
1. Permitir a importação de arquivos CSV com dados de vendas e estoque  
2. Tratar, normalizar e armazenar os dados em banco relacional (SQL) integrado à nuvem (AWS S3)  
3. Implementar autenticação de usuários (login/senha com tokens de segurança)  
4. Disponibilizar dashboards iniciais com gráficos simples  
5. Oferecer uma interface conversacional (chat) integrada a um modelo de linguagem natural (GPT/LLM), conectado ao banco de dados  
6. Gerar relatórios executivos textuais (boletins automáticos) com base nas informações armazenadas  
7. Enviar relatórios também por e-mail  
8. Garantir que as interfaces sejam responsivas (web + mobile)  

### 2.2 Requisitos Não Funcionais
1. Utilizar **React (web) e design responsivo mobile-first** para as interfaces  
2. Implementar a persistência de dados em banco SQL integrado à AWS  
3. Garantir **autenticação segura** com tokens (JWT)  
4. Assegurar um **tempo de resposta adequado** para o chat e consultas aos dados  
5. Criar documentação técnica com instruções de instalação, uso e arquitetura do sistema  
6. Hospedar a aplicação na nuvem (AWS Academy)  
7. Garantir **usabilidade e experiência fluida** no acesso web e mobile  

***
