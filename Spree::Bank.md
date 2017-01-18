Essa tabela apenas armazena a relação de Bancos disponíveis no Brasil e seus respectivos códigos (já que o Pagar.me solicita o código do Banco ao criar uma Conta Bancária). Ela pode ser populada pelo arquivo `db/seed.rb` da Gem.

Tabela
==============================================================
`spree_banks`

Cuidado apenas caso você possua uma tabela com mesmo nome. Se tiver, edite as migrations...

Colunas
==============================================================

Coluna | Tipo | Default | Descrição
------ | ---- | ------- | ------------
`name` | string | | Nome do banco *(obrigatório)*
`code` | string | | Código do banco *(obrigatório)*
`bookmarked` | boolean | `false` | Banco favoritado? (apenas para facilitar para encontrar os principais bancos)

Validações
==============================================================
- UNIQUENESS `code`

Scopes
==============================================================
### is_bookmarked
`where(bookmarked: true)`