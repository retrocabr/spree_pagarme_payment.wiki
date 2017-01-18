Esta é uma sub-classe de `Spree::PaymentMethod` necessária para se adicionar um novo Gateway. Ela é específica para o Gateway do Pagar.me implementado pela Gem, e inclui algumas preferências configuráveis pelo Admin e métodos exclusivos. As preferências são citadas na página sobre [Preferências](https://github.com/retrocabr/spree_pagarme_payment/wiki/Prefer%C3%AAncias).

Métodos da Instância
==============================================================
### available_methods
- **Retorna:**
 - (string) Formas de pagamento disponibilizadas ('boleto|credit_card')
- **Descrição:** Esse método retorna uma string com os métodos a serem fornecidos ao usuário. É possível personalizar esse método para a sua aplicação, mas ela é global e aplicado a qualquer pagamento deste Gateway.