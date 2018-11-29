Por que e como testar o código?
A razão de testar, e no nosso caso, de forma automatizada, são muitas, as principais são:

* Garantir o correto funcionamento da aplicação de forma automatizada
* Permitir refatorações, novas funcionalidades e mudanças, com feedback se quebramos, ou não, o código
* Ganhar tempo, evitando testes manuais
* Exercitar cenários de erro, com maior facilidade e rapidez, afinal, é muito mais simples simular um retorno inválido de uma API, durante o teste, do que testando manualmente


No cenário de front-end será desenvolvido em React Native, onde se utilizará o Jest para efetuar os testes. Já em back-end será utilizado o phpunit.