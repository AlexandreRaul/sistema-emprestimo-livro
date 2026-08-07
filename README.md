# Sistema de Empréstimo de Livros

API REST feita com **Node.js** e **Fastify** para controlar o acervo e os empréstimos de uma biblioteca — cadastro, atualização, empréstimo e devolução de livros, com os dados guardados em memória.

## Tecnologias

- Node.js (ES Modules)
- [Fastify](https://fastify.dev/)
- Banco de dados em memória (`database-memory.js`)

## Como rodar

```bash
npm install
npm run dev
```

O servidor sobe em `http://localhost:3000`.

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/books` | Lista todos os livros |
| `POST` | `/books` | Cadastra um livro (`title`, `author`, `year`, `category`) |
| `PUT` | `/books/:bookId` | Atualiza os dados de um livro |
| `DELETE` | `/books/:bookId` | Remove um livro (bloqueado se estiver emprestado) |
| `PATCH` | `/books/:bookId/borrow` | Registra o empréstimo do livro (`name` de quem pegou) |
| `PATCH` | `/books/:bookId/return` | Registra a devolução do livro |

Exemplos de requisição prontos em [`routes.http`](./routes.http) (extensão REST Client do VS Code).

## Regras de negócio

- `title`, `author`, `year` e `category` são obrigatórios no cadastro
- `year` precisa ser numérico e maior que zero
- Não é permitido cadastrar livro duplicado (mesmo título + autor)
- Um livro emprestado não pode ser excluído nem emprestado novamente até ser devolvido
