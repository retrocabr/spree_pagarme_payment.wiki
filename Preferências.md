No método de pagamento "Pagar.me" (criado no passo 2 da seção anterior), depois ter salvado pelo menos uma vez após ter definido o Provedor, aparecerão as preferências do método:

(boolean) auto_split
-------------------
- **default:** true
- Usa ou não as regras de split dos `Spree::LineItem`

(decimal) transfer_fee
-------------------
- **Default:** 3.67
- Valor padrão de TED/DOC de cada transferência.

(boolean) use_boleto
-------------------
- **Default:** true
- Permitir pagamento por boleto

(boolean) use_credit_cart
-------------------
- **Default:** true
- Permitir pagamento por cartão de crédito

*************************************************************************************************************

Formas de Pagamento
===================
- **Default:** "boleto,credit_card"

O Pagar.me oferece duas formas de pagamento: Boleto e Cartão de Crédito. É possível bloquear qualquer uma das formas de pagamento pelo Admin, editando as preferências `use_boleto` ou `use_credit_cart` (mostrado na seção anterior).

Mas é possível fazer algo ainda mais personalizado editando o método `available_methods` no modelo do `Spree::PaymentMethod::PagarmeMethod` (`app/models/spree/payment_method/pagarme_method.rb`).