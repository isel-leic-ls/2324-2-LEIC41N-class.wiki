## Plano de execução
> [Phase 0](https://github.com/isel-leic-ls/2425-2-common/wiki/Phase-0)

## Preparação a realizar até próxima aula
1. Definir e incluir a constituição dos [Grupos](https://github.com/isel-leic-ls/2425-2-common/wiki/LEIC41N-%E2%80%90-Groups)

1. Instalar as ferramentas (IntelliJ, java, git, postgres)

1. Realizar testes de utilização de git e gradle

1. Entender o enunciado da [Phase 0](https://github.com/isel-leic-ls/2425-2-common/wiki/Phase-0)

## Até próxima aula 

1. **Parte 1** - Clonar o repositório Common, Adicionar remote (repo do grupo), resolver conflitos e fazer push para o repo do grupo

1. **Parte 2** - Criar casos de teste e resolver erro de função

1. **Parte 3** - Criar casos de teste de ligação á BD
* Testes de Inserts (assert com select)
* Importante: Estado final do teste deverá ser o mesmo estado inicial
* Dicas para esta etapa: 
> Colocar o código todo na função de teste

> Opção de usar autocommit a false com rollback

> Criar acções inversas de recuperação de estado

<img src="https://www.isel.pt/sites/default/files/NoPath%20-%20Copy%402x_0.png" width="75" height="50">

## Checklist

***
|TASK|TEST|
|-|-|
|**Tools**|
|1. install git|git -v|
|2. install JDK|java -version |
|3. install IntelliJ |
|4. install PostgreSQL |psql -version|
||
|**Perform the following operations only once for each group**|
|10. Clone the group's repository|git clone <group-repo-url>.
|11. Add a remote pointing to the common repo|git remote add common https://github.com/isel-leic-ls/2425-2-common.git|
|12. Pull the contents from the common repo|git pull common main|
|13. Remove the current content of README.md and add the number and name of each group member (use the markdown format)|
|14. Create a commit containing those changes|
|15. Push the commits to the group's repository|git push origin main|
|**Correct errors and add tests**|
|21. Ensure you have an updated repo.
|22. Execute the unit tests using Gradle and check that there is an error|./gradlew test
|23. Create a project in IntelliJ using the recommendations of the previous classes| Import Gradle Project
|24. Execute the same testes now using the IntelliJ IDE| Run ExampleTest
|25. Correct the cause of the error and check that all tests are now correctly executed.
|26. Add more tests if necessary.
|27. Check, using the Gradle build script at the command line, that all the tests are executed with success.
|28. Publish all the changes (if any) to the local and group repository. Make one or more commits for this task.
|**Database configuration and connectivity test**|
|30. Create a database in the chosen DB Management system (i.e. Postgres) on your machine. Add a table to represent students.
|31. Make a set of tests to check that your system can read (i.e. SELECT), update (i.e. INSERT and UPDATE) and delete (i.e. DELETE) over the previous table, using the JDBC interface. Assign different tests to each member of the group.
|32. Publish the changes to the group repo.
|**Create tag**|
|40. Create a tag with the identifier 0.0.0 and publish it to the group repo|git tag -a 0.0.0 -m "Version 0.0.0"
|41. Push it - Performed only once per group| git push origin 0.0.0




