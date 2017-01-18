No método de pagamento "Pagar.me" (criado no passo 2 da seção anterior), depois ter salvado pelo menos uma vez após ter definido o Provedor, aparecerão as preferências do método:

#### (boolean) auto_split
-------------------------------------
*Default:* true

Usa ou não as regras de split dos `Spree::LineItem`

#### (decimal) transfer_fee
-------------------------------------
*Default:* 3.67

Valor padrão de TED/DOC de cada transferência.

#### (boolean) use_boleto
-------------------------------------
*Default:* true

Permitir pagamento por boleto

#### (boolean) use_credit_cart
-------------------------------------
*Default:* true

Permitir pagamento por cartão de crédito