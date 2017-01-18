Essa classe representa um produto em um Pedido, e é própria do Spree.

Métodos da Classe
==============================================================
### prioritize_for_split
- **Retorna:**
 - (selection) seleção de `Spree::LineItem`s
- **Descrição:** Esse método apenas ordena os `Spree::LineItem`s de um pedido, colocando em primeiro o que tiver maior prioridade no Split.

Métodos das Instâncias
==============================================================
### split_rule
- **Retorna:**
 - (Array) com as regras do Split relativo a este produto, um conjunto de `Hash` com as seguintes informações:
   - *recipient* (object): `Spree::PagarmeRecipient`
    - *value* (decimal): valor a ser repassado para esse Recebedor 
- **Descrição:** Esse método retorna uma lista de Regras de Split (em formato de `Hash`) relativo a este produto.