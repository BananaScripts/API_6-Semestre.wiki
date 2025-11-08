# Manual de Instalação do Sistema

Nessa página se encontra o manual de como rodar o Banco de dados, BackEnd e FrontEnd do projeto.

# Banco de dados

## Dependências

- **pgAdmin 4**  
  [Download pgAdmin 4](https://www.pgadmin.org/download/)
- **PostgreSQL**   
  [Download PostgreSQL](https://www.postgresql.org/download/)
---

### 1. Abra o pgAdmin 4
- Inicie o pgAdmin 4 no seu computador.  
- Faça login com seu **usuário PostgreSQL**.

---

### 2. Conecte-se ao servidor
- No painel esquerdo (**Browser**), clique no servidor PostgreSQL para expandir.  
- Se necessário, insira a senha do usuário.

---

### 3. Selecione o banco de dados
- Dentro do servidor, expanda a lista de bancos e **clique no banco** onde deseja executar o script.

---

### 4. Abra o Query Tool
- No menu superior, vá em:

Tools → Query Tool

- Uma nova aba chamada **Query Editor** será aberta.

---

### 5. Carregue o arquivo SQL
- Clique em:


File → Open File...

- Selecione o arquivo `script.sql` no seu computador, que está em:

\API_6-Semestre-Backend\sql\domrock.sql


O conteúdo do script aparecerá no editor de consultas.

---

### 6. Execute o script
- Clique no botão **▶️ Executar (Run)** na barra de ferramentas  
ou pressione a tecla **F5** no teclado.

O pgAdmin executará todos os comandos do arquivo SQL no banco de dados selecionado.

---

Se na parte inferior aparecer essa mensagem, significa que deu tudo certo:

Query returned successfully

---

# Backend 

## 1. Dependências

- **Python 3.10+**  
  [Download Python](https://www.python.org/downloads/)
---

## 2. Clonar o repositório

```bash
git clone https://github.com/BananaScripts/API_6-Semestre
```
## 3. Criar ambiente virtual
```bash
python -m venv venv
```
Ative o ambiente:

```bash
venv\Scripts\activate
```
## 4. Instalar dependências (dentro de API_6-Semestre-Backend)
```bash
pip install -r requirements.txt
```
## 5. Configurar variáveis de ambiente (.env)
Crie um arquivo .env dentro da pasta src/ com as seguintes chaves:

### configuração do banco

DB_HOST=localhost

DB_PORT=5432

DB_NAME=domrock

DB_USER=postgres

DB_PASSWORD=SENHADOSEUBANCO

### configuração pra enviar o email
EMAIL_REMETENTE=SEUGMAIL

SENHA_APP=SENHAGERADAPELOGMAIL

### configuração pro jwt e seu algoritmo
CHAVE = SUACHAVE

ALGORITMO = HS256

TOKEN_TIME_MINUTES = 1440

## 6. Rodar o backend localmente

Dentro da pasta principal (src/), execute:
```bash
uvicorn main:app --reload
```

## 7. Acessar a API

Após iniciar o servidor, acesse no navegador:

- http://127.0.0.1:8000

Você verá a resposta:
```bash
{
  "status": "ok",
  "msg": "API funcionando"
}
```

## 8. Documentação

- http://127.0.0.1:8000/docs

## 9. Upload de arquivos CSV

A API aceita uploads de CSVs de vendas ou estoque.

- POST /upload/{tipo}
```bash
curl -X POST "http://127.0.0.1:8000/upload/vendas" \
     -F "file=@caminho/do/arquivo.csv"
```

O arquivo será salvo em csv/uploads/ e importado para o banco de dados.

## 10. Envio de relatórios por e-mail

- POST /relatorios/enviar
```bash
{
  "email": "destinatario@exemplo.com"
}
```
O e-mail será enviado com um arquivo CSV em anexo contendo as métricas.

## 11. CRUD de usuários

Método	Endpoint	Descrição

POST	/usuario	Criar novo usuário

GET	/usuario/{id}	Buscar usuário por ID

PUT	/usuario/{id}	Atualizar usuário

DELETE	/usuario/{id}	Deletar usuário

## 12. Login e autenticação

- POST /login
```bash
{
  "username": "email_do_usuario",
  "password": "senha"
}
```
Retorna:
```bash
{
  "access_token": "xxxxxxxx",
  "token_type": "bearer"
}
```
## 13. Encerrando o servidor
Para parar o servidor, pressione CTRL + C no terminal.

# FrontEnd


## 1. Dependências

- **Node.js 18+**  
  [Download Node.js](https://nodejs.org/)
---

## 2. Instalar dependências

Acesse a pasta \API_6-Semestre-Frontend-Web

```bash
npm install
```
## 3. Configurar variáveis de ambiente
Crie um arquivo .env na raiz do projeto com o seguinte conteúdo:

VITE_API_BASE_URL=http://localhost:3000

## 4. Executar o projeto em modo de desenvolvimento

```bash
npm run dev
```
