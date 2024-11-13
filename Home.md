# C# com DDD

DDD não e uma arquitetura. O DDD (Domain Driven Design) é uma modelagem de software cujo objetivo é facilitar a implementação de regras e processos complexos, onde visa a divisão de responsabilidades por camadas e é independente da tecnologia utilizada. Ou seja, o DDD é uma filosofia voltado para o domínio do negócio.

Ciente do que foi citado acima, é sugerido criar uma arquitetura especifica para a construção da API.

## Entendendo a arquitetura utilizada

<img src="https://raw.githubusercontent.com/romulodeoliveira/AvoanteDigital/refs/heads/main/README/img/DDD.jpg">

1. **Application:** Porta de entrada, responsável por receber as requisições e direcioná-las para camadas mais internas
1. **Domain:** Um dos responsáveis pelo Core do projeto, contendo classes, enums e interfaces que poderão ser utilizadas para compor as regras de negócio
1. **Service:** Um dos responsáveis pelo Core do projeto, onde é utilizado o que há na camada Domínio para realizar, de fato, as regras de negócio
1. **Infra:** Camada para comunicação externa
   - Infra.Data: Responsável pela comunicação com banco de dados, realizando operações
   - Infra.CrossCutting: Responsável por registrar as dependências do projeto (IoC / DI), além de poder conter códigos reutilizáveis e comums para todo o projeto

### Referencias

Todas as soluções conhecem o domínio, mas o domínio não conhece nenhuma solução. Podemos referenciar um projeto seguindo o padrão de comando a seguir:

```Bash
cd AvoanteDigital.Domain/Tests/
```

```Bash
dotnet add reference ../AvoanteDigital.Domain/
```

Lembrando que, apesar de não estarem incluídos na imagem, os tests/ fazem parte do projeto. Eles conhecem apenas o domínio.

## Criando o projeto

Primeiro criamos uma solução vazia.

```bash
dotnet new sln
```

Depois criamos a estrutura de diretórios seguindo o seguinte padrão:

```bash
dotnet new classlib -o Projeto.Domain
```

```bash
dotnet new webapi -o Projeto.Domain.Api
```

```bash
dotnet new classlib -o Projeto.Domain.Service
```

```bash
dotnet new classlib -o Projeto.Domain.Infra.Data
```

```bash
dotnet new classlib -o Projeto.Domain.Infra.CrossCutting
```

```bash
dotnet new mstest -o Projeto.Domain.Tests
```

Na camada de aplicação (Projeto.Domain.Api/), geramos um projeto do tipo ASP.Net Core Web Application.

Nas camadas de domínio (Projeto.Domain/), serviço (Projeto.Domain.Service/) e infraestrutura (Projeto.Domain.Infra/), geramos projetos do tipo Class Library (.Net Core).

E, por último, os testes (Projeto.Domain.Tests/) do tipo mstest.

Depois referenciamos os projetos:

```bash
dotnet sln add ./AvoanteDigital.Domain/
```

```bash
dotnet sln add ./AvoanteDigital.Domain/Api/
```

etc.

A estrutura final da solução ficará parecida com isto:

<img src="https://raw.githubusercontent.com/romulodeoliveira/AvoanteDigital/refs/heads/main/README/img/solu%C3%A7%C3%B5es.png">

## Implementação

Antes de colocar a mão na massa, vamos adicionar alguns pacotes na nossa solução:

| PACOTE                                                    | CAMADA      | CAMADA     |
| --------------------------------------------------------- | ----------- | ---------- |
| `dotnet add package AutoMapper`                           | Application | Domain     |
| `dotnet add package FluentValidation.AspNetCore`          | Domain      | Service    |
| `dotnet add package Microsoft.EntityFrameworkCore.Design` | Application | Infra.Data |
| `dotnet add package Microsoft.EntityFrameworkCore.Tools`  | Application | Infra.Data |
| `dotnet add package MySqlConnector`                       | Application | Infra.Data |
| `dotnet add package Pomelo.EntityFrameworkCore.MySql`     | Application | Infra.Data |

### Camada Domain

De início, neste camada, criamos dois diretórios (Entities/ e interfaces/). Um para declarar entidades e o outro para interfaces.

- Diretório de entidades: criamos a classe Entity. Essa classe conterá propriedades base.

```C#
namespace AvoanteDigital.Domain.Entities;

public abstract class Entity: IEquatable<Entity>
{
    public Entity(Guid id)
    {
        Id = Guid.NewGuid();
    }

    public Guid Id { get; private set; }

    public bool Equals(Entity other)
    {
        return Id == (other.Id);
    }
}
```

- Diretório de entidades: aqui criamos também a classe Customer, que será nossa classe de domínio e herdará de Entity. Essa classe funcionará como um DTO.

```C#
namespace AvoanteDigital.Domain.Entities;

public class Customer : Entity
{
    public string Name { get; private set; }

    public String Email { get; private set; }

    public string TelephoneNumber { get; private set; }

    public DateTime CreatedAt { get; } = DateTime.UtcNow;

    public DateTime? UpdatedAt { get; private set; }
}
```

- Diretório de interfaces: aqui vamos declarar interfaces genéricas, as quais receberão um Generics para identificar a classe de domínio que está sendo tratada no momento, onde serão referente ao repositório de acesso a base de dados e ao serviço que conterá algumas regras de negócio.
  Na pasta destinada as interfaces, desenvolve-se as mesmas referentes a implementação de repositórios e serviços.
  Na interface IBaseRepository, é necessário informar apenas a entidade de domínio (TEntity).

```C#
using AvoanteDigital.Domain.Entities;

namespace AvoanteDigital.Domain.Interfaces;

public interface IBaseRepository<TEntity> where TEntity : Entity
{
    void Insert(TEntity obj);

    void Update(TEntity obj);

    void Delete(int id);

    IList<TEntity> Select();

    TEntity Select(int id);
}
```

- Diretório de interfaces: na interface IBaseService, além de informarmos a classe de domínio (TEntity) alguns métodos (Add, Update e Get) receberão mais alguns Generics, sendo:

  - TInputModel: classe modelo responsável por receber os dados de entrada da API
  - TOutputModel: classe modelo responsável por retornar os dados de uma requisição
  - TValidator: classe que contém as validações necessárias para o nosso domínio específico

```C#
using AvoanteDigital.Domain.Entities;
using FluentValidation;

namespace AvoanteDigital.Domain.Interfaces;

public interface IBaseService<TEntity> where TEntity : Entity
{
    TOutputModel Add<TInputModel, TOutputModel, TValidator>(TInputModel inputModel)
        where TValidator : AbstractValidator<TEntity>
        where TInputModel : class
        where TOutputModel : class;

    void Delete(int id);

    IEnumerable<TOutputModel> Get<TOutputModel>() where TOutputModel : class;

    TOutputModel GetById<TOutputModel>(int id) where TOutputModel : class;

    TOutputModel Update<TInputModel, TOutputModel, TValidator>(TInputModel inputModel)
        where TValidator : AbstractValidator<TEntity>
        where TInputModel : class
        where TOutputModel : class;
}
```
