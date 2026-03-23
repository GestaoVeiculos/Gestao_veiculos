# 🚗 VehicleGuard API

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![.NET](https://img.shields.io/badge/.NET-ASP.NET%20Core-blue)
![Database](https://img.shields.io/badge/database-SQLite-lightgrey)
![Auth](https://img.shields.io/badge/auth-JWT-orange)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📌 Descrição

A **VehicleGuard API** é uma API REST desenvolvida em C# com o objetivo de gerenciar veículos em um contexto semelhante ao de seguradoras ou associações veiculares.

O sistema permite o controle completo de veículos, incluindo cadastro, consulta, atualização, remoção e gerenciamento de status, além de implementar autenticação segura via JWT.

---

## 🎯 Objetivo

Fornecer uma API robusta e organizada que permita:

- ✅ Gerenciamento completo de veículos  
- ✅ Controle de status com regras de negócio  
- ✅ Autenticação e autorização com JWT  
- ✅ Persistência de dados em banco  
- ✅ Tratamento padronizado de erros HTTP  

---

## 🧱 Arquitetura

O projeto segue o padrão de **arquitetura em camadas**:


Controllers → Services → Data → Database
↘ DTOs ↙


### 📂 Estrutura de Pastas


/Controllers
/Models
/DTOs
/Data
/Services
/Middlewares
/Configurations


---

## 🔐 Autenticação

A API utiliza autenticação baseada em **JWT (JSON Web Token)**.

### 🔄 Fluxo de autenticação

```text
1. Usuário realiza login
2. API gera um token JWT
3. Cliente envia o token nas requisições
4. API valida o token automaticamente
🚗 Funcionalidades
🔹 Veículos
Cadastro de veículos
Listagem de veículos
Busca por ID
Busca por placa
Atualização de dados
Remoção de veículos
🔹 Controle de Status

Cada veículo possui um status:

Ativo
EmVistoria
Aprovado
Bloqueado
⚙️ Regras de Negócio
❌ Não permitir placas duplicadas
❌ Não permitir exclusão de veículos bloqueados
🔄 Controle de fluxo de status
📅 Data de cadastro automática
📡 Endpoints
🔐 Autenticação
POST /api/auth/login
POST /api/auth/register
🚗 Veículos
GET    /api/veiculos
GET    /api/veiculos/{id}
GET    /api/veiculos/placa/{placa}
POST   /api/veiculos
PUT    /api/veiculos/{id}
DELETE /api/veiculos/{id}
PATCH  /api/veiculos/{id}/status
🗄️ Banco de Dados
Entity Framework Core
SQLite
⚠️ Tratamento de Erros

A API retorna respostas padronizadas:

Código	Descrição
200	OK
201	Criado
400	Bad Request
401	Unauthorized
404	Not Found
500	Internal Server Error
🧪 Testes

A API pode ser testada utilizando:

🔹 Swagger (integrado)
🔹 Postman
🔹 Insomnia
🚀 Tecnologias Utilizadas
C#
ASP.NET Core
Entity Framework Core
SQLite
JWT
📊 Status do Projeto
+ Estrutura inicial criada
+ Arquitetura definida
- Endpoints em desenvolvimento
- Autenticação em desenvolvimento
👥 Integrantes
👨‍💻 Andrey Yan
👨‍💻 Felipe Biver
👨‍💻 Carlos Gabriel
📌 Considerações Finais

Este projeto foi desenvolvido com foco em:

🧠 Boas práticas de desenvolvimento
🧱 Organização em camadas
🔐 Segurança com autenticação JWT
⚙️ Aplicação de regras de negócio reais
