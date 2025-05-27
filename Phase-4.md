<img src="https://www.isel.pt/sites/default/files/NoPath%20-%20Copy%402x_0.png" width="75" height="50">

***

## 28/05/2025 Sumário

1. Notas sobre a Ficha de avaliação
2. Phase 4 - Resumo
3. Phase 4 - Noções Docker
4. Phase 4 - Deploy no Render
5. Entrega do trabalho:
>  Entrega final do projeto passou para dia 15 de Junho, não temos aulas na última semana, mas mantemos 3 semanas para cada etapa

> Refactoring code

> Report

> 1.0.0 tag 


<br>

***
## 1. Notas sobre a Ficha de avaliação

* Avaliações: [Avaliações](https://2425moodle.isel.pt/pluginfile.php/1282307/mod_resource/content/1/Fichas-LEIC41d-LEIC43D%20-%20Pauta.pdf)
* Breves Comentários:
   * Uso de DTO
   * Sobre de JDBC

***
## 2. Phase 4 - Resumo

* [Enunciado](https://github.com/isel-leic-ls/2425-2-common/wiki/Phase-4)
* Operações adicionais:
   * Update the create player operation, to receive a password
   * Create a new operation that receives the player name and password, and returns the player token and id
* Single Page Application
   * Produce views to create a new player (Sign Up) and to obtain the player's token (Login).
   * The received token should be stored until the player closes the browser window/tab or explicitly executes logout.

***
## 4. Phase 4 - Conceitos Docker
* Visualização (HW / SO / Sistema Virtualização / VM / Docker)
* Imagens e Containers
* Dockerfile / Build / Push
* Comandos:
> build
> push
> run
> ps

***
## 4. Phase 4 - Deploy no Render
* [Render Checklist](https://github.com/isel-leic-ls/2425-2-common/wiki/Phase-4#hosting-on-render)
* Cábulas para o dry-run:

```shell
db-ls-2425-2-LEIC41N-G00
```

```shell
docker build -t fstn75/img-ls-2425-2-leic41n-g00 .
```

```shell
docker push fstn75/img-ls-2425-2-leic41n-g00
```

```shell
service-ls-2425-2-leic41n-g00
```
```shell
docker.io/fstn75/img-ls-2425-2-leic41n-g00:latest
```
```shell
https://img-ls-2425-2-leic41n-g00.onrender.com
```

```shell
docker run -d -p 9000:8080 --env PORT=8080 --env JDBC_DATABASE_URL="[jdbc:postgresql://host.docker.internal/<database>?user=<username>&password=<password>](postgresql://db_ls_2425_2_n_g00_user:Y0YJXsh22Cv3kJ18dBi0XSOctDV1CgWP@dpg-d0r2gr1r0fns73avp0og-a.frankfurt-postgres.render.com/db_ls_2425_2_n_g00)" fstn75/img-ls-2425-2-leic41n-g00:latest
```

`