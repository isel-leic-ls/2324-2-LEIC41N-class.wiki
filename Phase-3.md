<img src="https://www.isel.pt/sites/default/files/NoPath%20-%20Copy%402x_0.png" width="75" height="50">

<br>

[Fase 3 - Enunciado](https://github.com/isel-leic-ls/2425-2-common/wiki/Phase-3)

Notas para fase 2: [Notas](https://github.com/isel-leic-ls/2324-2-LEIC41N-class/blob/5f7517481d7cd1f13d1da6f0e6dc798c94612be3/images/notas_fase2.pdf)

***

## 30/04/2025 Sumário

### Checklist Demo
* [Checklist](https://github.com/isel-leic-ls/2425-2-common/wiki/Demonstration)

### Zoom Meeting
* [Zoom](https://videoconf-colibri.zoom.us/j/92461337661?pwd=jH1YVayYOW9Qtpl48mJ54yyCbVyA7U.1)

## Notas Próximas aulas

* Ficha de aferição (em sala, individual com variante, com consulta, sem chatgpt)

* Intro á fase 3

## Checklist de validação da Fase 2.
1. Demo:
   1. GetClubs
   1. Paginação
   1. GetClub
   1. Ver status code de club com id que não existe
   1. Formatos JSON
   1. Códigos de erro HTTP
1. Código:
   1. Estrutura de packages por dominio
   1. acesso a dados ("use")
   1. Injeção
   1. Repetição de código
   1. Tratamento de erros
   1. Testes
1. Capacidades
   1. Uso de entidades de dominio
   1. Uso de DTO
1. Segurança
   1. Token:  Com token para modificações

nota: Não é uma checklist exaustiva. 


***

### Considerações gerais após Demo
1. Devolver Json em caso de erros
2. Devolver 404 em caso de not found
3. Implementar a paginação
4. Rever as Path variables baseado nos domínios e hierarquias
5. Remover todos os erros no build por linha de comando
6. Gerir conexões á BD
7. Gerir devidamente os erros de datas inválidas
8. Inputs quando vão no Body deverão ter formato Json
9. Corrigir todos os erros de Lint
10. Implementar vistas únicas com as navegações do enunciado
11. Todas as operações de create deverão devolver pelo menos o id e em formato json


