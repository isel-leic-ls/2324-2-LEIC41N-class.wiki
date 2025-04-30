<img src="https://www.isel.pt/sites/default/files/NoPath%20-%20Copy%402x_0.png" width="75" height="50">

***
## Introdução ao Trabalho

<br>

1. **Enunciado do trabalho** [https://github.com/isel-leic-ls/2425-2-common/wiki/Phase-1](https://github.com/isel-leic-ls/2425-2-common/wiki/Phase-1)

## Modelo Agile
1. **Issues Git**
1. **Kan Ban**

## Estrutura da aplicação
1. **Repositório Common**
1. **build.gradle.kts** - [O que há de novo?](https://github.com/isel-leic-ls/2425-2-common/blob/main/build.gradle.kts)
1. **Arquitetura Alto nivel** - Layers
1. **Estrutura Alto nivel** - Packages e dependencias

`courtsServer.kt -> courtsWebApi.kt -> courtsServices.kt -> courtsDataMem.kt`

`courtsServer.kt -> usersWebApi.kt -> usersServices.kt -> usersDataMem.kt`

## API
1. **REST**
1. **JSON**
1. **PATH Variables**
1. **Headers** - (e.g Authorization)
1. **VERBS** - GET, PUT, DELETE, POST, PATCH

## Http4k
1. **Server** - [Sample](https://github.com/isel-leic-ls/2425-2-common/blob/main/src/main/kotlin/pt/isel/ls/http/HTTPServer.kt)
1. Routes
1. Estrutura de um handler
 * Log
 * request object (query, path, body)
 * response object (status, header, body)
 * Json.encodeToString / Json.decodeFromString / @Serializable


<img src="https://www.isel.pt/sites/default/files/NoPath%20-%20Copy%402x_0.png" width="75" height="50">

<br>

## Tratamento de erros
* através de excepções

* Criar as exceções a nivel dos serviços

* Na webApi catch/mapear as exceções de negócio em códigos de erro http e Body
   * 20x OK
   * 40x Erros aplicacionais (e.g 404 Not Found)
   * 50x Erros de servidor

## Estruturas de dados
![](https://github.com/isel-leic-ls/FSTN/blob/main/images/packages.png)

* Entidades de Dominio
```kotlin
class User(
    val id: Long,
    val name: String
)
```


* Data Transfer Object (DTO)
```kotlin
data class UserCreateRequest(
    val name: String
)

fun UserCreateRequest.toEntity() = User(
    name = name
)

data class UserUpdateRequest(
    val name: String
)

fun UserUpdateRequest.toEntity(id: Long) = User(
    id = id,
    name = name
)

// RESPONSE

data class UserResponse(
    val id: Long,
    val name: String
)

fun User.toResponse() = UserResponse(
    id = id,
    name = name
)
```


## Testes á API
> A documentação da API (ficheiro yaml openAPI) deverá ser realizada manualmente


> **Opção 1: Importar a App e fazer pedidos com a mesma.**

Na prática é necessário importar a "app" com os vários routes. O mais simples é retirar a "app" dentro do main do courtsServer de forma que possa ser importado pela class de teste
```gradle

// When: A GET request is made for the club
val request = Request(Method.GET, "/clubs/$clubId")

val response: Response = app(request)
// Then: The response should be OK with the club data
assertEquals(Status.OK, response.status)
```


## Revisão de Grupo
- Cada Grupo entrará na sua BreakDown Room
- Em Grupo deverão avançar com os vossos trabalhos até que o professor entre na Room do Grupo
- Por grupo será solicitado que partilhem o ecrã para em conjunto visualizar o estado de:
    - Estrutura: 
        - WebApi
        - Services
        - Data
        - Entidades de Dominio
        - DTOs
    - Testes
    - Modelo de dados: Memória
    - Definição dos caminhos e metodos HTTP
    - Participação




<img src="https://www.isel.pt/sites/default/files/NoPath%20-%20Copy%402x_0.png" width="75" height="50">

<br>

## Revisão
- Data Entrega 29/03
- Relatório .md da pasta docs
- API é para documentarem formato openAPI
- Paginação poderá ficar para após sábado
- Repositório em memória e Database

- Security Filters Http4K
[https://www.http4k.org/howto/secure_and_auth_http/](https://www.http4k.org/howto/secure_and_auth_http/)





