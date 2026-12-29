# VantaGym API

Backend da aplicação **VantaGym**, desenvolvido em C# com .NET, responsável pelo gerenciamento de usuários, fichas de treino, exercícios e histórico de atividades físicas.

## 🚀 Tecnologias

- C#
- .NET
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server
- JWT Authentication
- Groq API

## ⚙️ Funcionalidades

- Autenticação e autorização de usuários.
- Gerenciamento de usuários.
- Criação e gerenciamento de fichas de treino com auxílio de inteligência artificial.
- Cadastro e organização de exercícios.
- Registro e consulta do histórico de treinos.
- Proteção de endpoints e controle de acesso.

## 🏗️ Arquitetura

O projeto possui uma estrutura organizada em camadas, promovendo a separação de responsabilidades, manutenção e evolução da aplicação.

- **Controllers:** recebem e processam as requisições HTTP.
- **Aplicações:** concentram as regras de negócio.
- **Repositórios:** responsáveis pelo acesso e persistência dos dados.
- **Services:** realizam integrações com serviços externos, como a API da Groq.
- **DTOs:** organizam a transferência de dados entre as camadas.

## 🔐 Segurança

A API utiliza autenticação baseada em JWT, integrada ao ASP.NET Core, para validar usuários e controlar o acesso aos recursos protegidos.

## 🛠️ Como executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/VantaGym/VantaGym.API.git
   ```

2. Acesse o diretório do projeto.

3. Configure a conexão com o banco de dados e as demais variáveis necessárias.

4. Execute as migrations, caso necessário.

5. Inicie a aplicação:

   ```bash
   dotnet run
   ```

## 📌 Sobre o projeto

O VantaGym é uma aplicação full stack desenvolvida para gerenciamento de treinos, integrando recursos de inteligência artificial para auxiliar na criação de fichas personalizadas. O projeto explora conceitos de desenvolvimento de APIs REST, arquitetura em camadas, persistência de dados, autenticação e integração com serviços externos.
