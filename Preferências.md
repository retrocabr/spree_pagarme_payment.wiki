## Opções:

No método de pagamento "Pagar.me" (criado no passo 2 da seção anterior), depois ter salvado pelo menos uma vez após ter definido o Provedor, aparecerão as preferências do método:

Opção           | Tipo    | Default | Descrição
--------------- | ------- | ------- | ---------------------------------------------------
auto_split      | boolean | true    | Usa ou não as regras de split dos `Spree::LineItem`
transfer_fee    | decimal | 3.67    | Valor padrão de TED/DOC de cada transferência
use_boleto      | boolean | true    | Permitir pagamento por boleto
use_credit_cart | boolean | true    | Permitir pagamento por cartão de crédito