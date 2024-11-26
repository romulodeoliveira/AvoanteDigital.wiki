# C# com DDD

DDD não e uma arquitetura. O DDD (Domain Driven Design) é uma modelagem de software cujo objetivo é facilitar a implementação de regras e processos complexos, onde visa a divisão de responsabilidades por camadas e é independente da tecnologia utilizada. Ou seja, o DDD é uma filosofia voltado para o domínio do negócio.

Ciente do que foi citado acima, é sugerido criar uma arquitetura especifica para a construção da API.

## Entendendo a arquitetura utilizada

<img src="https://raw.githubusercontent.com/romulodeoliveira/AvoanteDigital/refs/heads/main/README/img/DDD.jpg">

1. **Api:** Porta de entrada, responsável por receber as requisições e direcioná-las para camadas mais internas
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
dotnet new webapi -o Projeto.Api
```

```bash
dotnet new classlib -o Projeto.Service
```

```bash
dotnet new classlib -o Projeto.Infra
```

```bash
dotnet new mstest -o Projeto.Domain.Tests
```

Na camada de aplicação (Projeto.Api/), geramos um projeto do tipo ASP.Net Core Web Application.

Nas camadas de domínio (Projeto.Domain/), serviço (Projeto.Service/) e infraestrutura (Projeto.Infra/), geramos projetos do tipo Class Library (.Net Core).

E, por último, os testes (Projeto.Domain.Tests/) do tipo mstest.

Depois referenciamos os projetos:

```bash
dotnet sln add ./Projeto.Domain/
```

```bash
dotnet sln add ./Projeto.Api/
```

etc.

A estrutura final da solução ficará parecida com isto:

<img src="https://raw.githubusercontent.com/romulodeoliveira/AvoanteDigital/refs/heads/main/README/img/solu%C3%A7%C3%B5es.png">

### Comandos Úteis

Para adicionar e executar uma nova migração:

```Bash
dotnet ef migrations add Migration0001 --project ./AvoanteDigital.Infra/
```

```Bash
dotnet ef database update --project ./AvoanteDigital.Infra/
```

Para executar o projeto:

```Bash
dotnet run --project ./AvoanteDigital.Api/
```

## Bibliografia

[Conventional Commits Pattern](https://medium.com/linkapi-solutions/conventional-commits-pattern-3778d1a1e657)

[Começando com .NET Core, com Arquitetura em Camadas](https://alexalvess.medium.com/criando-uma-api-em-net-core-baseado-na-arquitetura-ddd-2c6a409c686)

[Uma arquitetura, em .Net Core, baseada nos princípios do DDD](https://github.com/alexalvess/layer-architecture/wiki/Uma-arquitetura,-em-.Net-Core,-baseada-nos-princ%C3%ADpios-do-DDD)
