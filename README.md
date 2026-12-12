# Estudo de Python: API REST com Flask

API educacional para cadastro de usuários e gerenciamento de refeições, registrando se cada refeição está dentro ou fora da dieta.

## Tecnologias

- Python e Flask 2.3.0
- Flask-SQLAlchemy 3.1.1
- Flask-Login 0.6.2
- SQLite

As versões acima constam no `requirements.txt` do projeto.

## Funcionalidades implementadas

- Criar usuário com nome, e-mail e senha.
- Iniciar e encerrar uma sessão de usuário.
- Criar refeições associadas ao usuário autenticado.
- Consultar os dados do usuário e suas refeições.
- Excluir uma refeição própria.
- Excluir a conta e as refeições associadas.

As refeições possuem nome, descrição opcional, data e hora de criação e indicador `is_diet`.

## Rotas

| Método | Rota | Função | Requer login |
|---|---|---|---|
| POST | `/user` | Cadastrar usuário | Não |
| POST | `/login` | Tentar iniciar sessão | Não |
| GET | `/login` | Retornar mensagem de teste | Não |
| GET | `/logout` | Encerrar sessão | Sim |
| POST | `/meal` | Cadastrar refeição | Sim |
| GET | `/user/me` | Consultar usuário e refeições | Sim |
| POST | `/meal/delete` | Excluir refeição por `meal_id` | Sim |
| POST | `/user/delete` | Excluir usuário e refeições | Sim |

### Exemplos de JSON

Cadastro de usuário (`POST /user`):

```json
{"name":"Exemplo","email":"exemplo@teste.com","password":"senha-de-teste"}
```

Tentativa de login (`POST /login`):

```json
{"name":"Exemplo","email":"exemplo@teste.com","password":"senha-de-teste"}
```

Cadastro de refeição (`POST /meal`, após autenticação):

```json
{"name":"Almoço","description":"Arroz e legumes","is_diet":true}
```

Exclusão de refeição (`POST /meal/delete`):

```json
{"meal_id":1}
```

As rotas autenticadas dependem do cookie de sessão do Flask-Login.

## Execução local

1. Instale Python e crie um ambiente virtual, se desejar.
2. Na pasta do projeto, instale as dependências:

```bash
pip install -r requirements.txt
```

3. Inicie a aplicação:

```bash
python app.py
```

O código configura um banco SQLite (`sqlite:///database.db`) e cria as tabelas na inicialização. Por padrão, o servidor de desenvolvimento Flask usa `http://127.0.0.1:5000`.

## Conceitos praticados

Criação de rotas HTTP, manipulação de JSON, modelos relacionais, persistência com ORM, autenticação baseada em sessão e associação de registros a usuários.

## Limitações e segurança

**Projeto de estudo, não adequado para produção.** O código armazena senhas sem hash, define uma chave secreta fixa, inicia com `debug=True` e possui um problema na implementação de `POST /login`: em determinadas condições, pode responder com sucesso sem autenticar o usuário. Além disso, o projeto não implementa uma rota para atualizar refeições. Não utilize dados pessoais reais ou senhas reutilizadas em testes.

As rotas e exemplos documentam a implementação existente; não significam que todos os fluxos tenham sido testados ou estejam corretos.
