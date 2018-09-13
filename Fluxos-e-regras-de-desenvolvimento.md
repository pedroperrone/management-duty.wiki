## Fluxo de desenvolvimento:
* Sempre criar novos branchs para fazer alterações no código. Nunca, sob hipótese alguma, fazer um commit no master. Para mesclar ao master, deve ser aberto um Pull Request;
* Evitar ao máximo mesclar um Pull Request aberto por si mesmo. Buscar que ao menos uma pessoa revise o PR e o mescle.
* Procurar sempre cobrir o código adicionado/alterado com testes automatizados;
* Não mesclar o PR sob hipótese alguma se os testes automatizados não estiverem passando;
* Evitar ao máximo mesclar PRs que estejam aumentando o número de issues no Codeclimate;
* Nomes de branchs e pull requests devem iniciar com `feature/`, `refactoring/` ou `bugfix/`. Este prefixo especifica o tipo da alteração proposta e deve ser seguido com informações a respeito da modificação (e.g. `feature/shift-exchange` ou `refactoring/users-controller`.

## Regras de codestyle:

Seguir o Ruby Style Guide (https://github.com/rubensmabueno/ruby-style-guide/blob/master/README-PT-BR.md), que contém regras como usar dois espaços para nível de identação, usar espaços entre operadores aritméticos e pôr uma linha vazia no fim do arquivo.