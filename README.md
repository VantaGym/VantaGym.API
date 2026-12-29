# VantaGym API

Backend da aplicação **VantaGym**, desenvolvido em C# com .NET, responsável por gerenciar usuários, fichas de treino, exercícios e histórico de atividades físicas.

## 🚀 Tecnologias

- C#
- .NET
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server
- JWT Authentication

## ⚙️ Funcionalidades

- Autenticação e autorização de usuários.
- Gerenciamento de usuários.
- Criação e gerenciamento de fichas de treino com auxílio de IA.
- Cadastro e organização de exercícios.
- Registro e consulta do histórico de treinos.
- Proteção de endpoints e controle de acesso.

## 🏗️ Arquitetura

O projeto possui uma estrutura organizada para separar responsabilidades e facilitar a manutenção e evolução da aplicação.

- **Controllers:** recebem e processam as requisições HTTP.
- **Aplicações:** concentram as regras de negócio.
- **Repositórios:** responsáveis pelo acesso aos dados.
- **Service:** responsável por consumir a API Groq.
- **DTOs:** organizam a transferência de informações entre as camadas.

## 🔐 Segurança

A API utiliza autenticação baseada em JWT para validar usuários e controlar o acesso aos recursos protegidos.

## 🛠️ Como executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/VantaGym/VantaGym.API.git
   ```

2. Acesse a pasta do projeto.

3. Configure a conexão com o banco de dados.

4. Execute as migrations, caso necessário.

5. Inicie a aplicação:

   ```bash
  
