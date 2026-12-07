# CleanArchitecture API

API em ASP.NET Core (.NET 9) com cadastro de usuários, feita para praticar Clean Architecture. Projeto de estudo, baseado na playlist do professor Macoratti: https://youtu.be/luyGoZa9is4

## Camadas

```
Domain            entidades (User) e interfaces dos repositórios
Application       casos de uso com MediatR, validação com FluentValidation, mapeamento com AutoMapper
Persistence       Entity Framework Core com SQLite, repositórios e Unit of Work
API               controllers, Swagger e configuração de CORS
```

A dependência aponta sempre para dentro: a API conhece a Application, a Application conhece o Domain, e o Domain não depende de ninguém. Cada operação é um caso de uso próprio (`CreateUser`, `GetAllUser`, `UpdateUser`, `DeleteUser`), com request, response, validator, mapper e handler.

## Endpoints

| Método | Rota | Descrição |
| :-- | :-- | :-- |
| GET | `/api/users` | Lista usuários |
| POST | `/api/users` | Cria usuário (`name` de 3 a 50 caracteres, `email` válido de até 50) |
| PUT | `/api/users/{id}` | Atualiza usuário |
| DELETE | `/api/users/{id}` | Remove usuário |

## Como rodar

Precisa do [.NET 9 SDK](https://dotnet.microsoft.com/download).

```bash
dotnet run --project CleanArchitecture.API
```

O banco SQLite (`usersdb.db`) é criado na primeira execução. A documentação interativa fica no Swagger da aplicação, em `/swagger`.

## Tecnologias

C#, ASP.NET Core, .NET 9, MediatR, FluentValidation, AutoMapper, Entity Framework Core, SQLite, Swagger.

## Testes

O projeto `CleanArchitecture.Test` existe, mas só tem o teste vazio do modelo do xUnit. Os testes ainda não foram escritos.
