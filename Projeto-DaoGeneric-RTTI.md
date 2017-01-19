Este é um projeto que tem a finalidade de facilitar o Crud orientado a objeto em Delphi.

Devido a minha experiência com Java, mais especifico com Hibernate, senti falta de uma solução enxuta que me retornasse meus objetos em uma lista.

Toda vez que precisava criar uma consulta diferente, tinha que replicar um função, e quando inseria um campo em uma tabela, logo já tinha que dar manutenção em todas as funções.

Devido a busca de melhor performance, evitando problemas, e até por opção minha não quero implementar mapeamento de entidades relacionais deste projeto. Talvez implemento posteriormente um função de preenchimento de listas de objetos. Ex: Carrego todos os itens, carrego todos os cupons, carrego todos os produto e clientes e esta função preenche os objetos referente dentro de cada classe.

Lembrando que é um projeto novo então ele está um pouco desorganizado, sem muitos padrões. Mas espero que consiga melhorando-o gradativamente.

Em testes realizados em três tabelas com o banco FireBird, o sistema recuperou 55349 registro da tabela de produtos, 2553 registro da tabela de cupom e 317529 registro da tabela de contatos em 8,244 segundos.

