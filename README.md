# Book Exchange API · Back-end do SEBO Online

API REST e servidor de chat em tempo real do **SEBO Online**, plataforma de troca de livros feita na disciplina de Web 2. Gerencia contas, estantes, lista de desejos e as conversas entre os leitores.

Este repositório é o back-end separado. A interface está em [book-exchange-frontend](https://github.com/ViniciusAdati/book-exchange-frontend), e o projeto completo, com front, API e MySQL num único `docker-compose`, está em [sebo-online-book-exchange](https://github.com/ViniciusAdati/sebo-online-book-exchange).

| Página inicial | Chat da negociação |
|:---:|:---:|
| ![Página inicial](assets/02-inicio.png) | ![Chat](assets/08-chat.png) |

## O que a API faz

- Cadastro e login com JWT; senhas guardadas com bcrypt.
- Estante de cada usuário: adicionar, listar e remover livros.
- Lista de desejos com os livros de outras pessoas.
- Perfil público e edição do próprio perfil (nome, cidade e estado).
- Números da página inicial calculados no banco.
- Chat em tempo real com Socket.io, histórico salvo no MySQL e notificação de mensagem nova.

**Segurança:** o socket se autentica com o mesmo JWT da API (o remetente da mensagem vem do token), só participantes leem uma conversa e todas as credenciais vêm de variáveis de ambiente.

## Rotas

| Método | Rota | Login | O que faz |
|---|---|:---:|---|
| POST | `/api/auth/register` | | Cria conta |
| POST | `/api/auth/login` | | Devolve o token JWT |
| GET | `/api/inventory/recent` | | Livros adicionados recentemente |
| GET | `/api/inventory/by-user/:id` | | Livros disponíveis de um usuário |
| GET | `/api/inventory/my-books` | ✔ | Minha estante |
| POST | `/api/inventory` | ✔ | Adiciona livro à estante |
| DELETE | `/api/inventory/item/:id` | ✔ | Remove livro da estante |
| GET | `/api/users/community` | | Membros e quantidade de livros |
| GET | `/api/users/:id` | | Perfil público |
| GET · PUT | `/api/users/me` | ✔ | Ler e editar o próprio perfil |
| GET | `/api/users/me/stats` | ✔ | Números da página inicial |
| GET | `/api/wishlist` · `/api/wishlist/items` | ✔ | IDs ou livros da lista de desejos |
| POST | `/api/wishlist/toggle` | ✔ | Adiciona ou remove da lista |
| GET | `/api/chat/conversations` | ✔ | Conversas com a última mensagem |
| POST | `/api/chat/initiate` | ✔ | Abre (ou reaproveita) a conversa com alguém |
| GET | `/api/chat/history/:id` | ✔ | Mensagens de uma conversa |

Eventos do Socket.io (caminho `/api/socket.io`, token em `auth.token`): `join_room`, `send_message`, `receive_message` e `new_message_notification`.

## Tecnologias

Node.js · TypeScript · Express 5 · Socket.io · MySQL2 · JWT · bcrypt · dotenv

## Como rodar

Precisa de Node.js 20+ e de um MySQL 8.

1. Crie o banco e as tabelas com o script do projeto:
   ```bash
   mysql -u root -p < init.sql
   ```
2. Copie `.env.example` para `.env` e ajuste a senha do MySQL e o `JWT_SECRET`.
3. Instale e rode:
   ```bash
   npm install
   npm run dev
   ```
   A API sobe em http://localhost:3000.
4. (Opcional) Crie dados de demonstração: usuários, livros, desejos e uma conversa.
   ```bash
   npm run seed
   ```
   Contas: `ana@sebo.demo`, `bruno@sebo.demo` e `carla@sebo.demo`, todas com a senha `demo1234`.

Para produção: `npm run build` e `npm start`.
