Essa é uma classe cuja instância é associada a um pagamento de método "Pagar.me", e equivale a uma Transação no sistema do Pagar.me. A cada tentativa de pagamento do comprador, é criado um novo pagamento (`Spree::Payment`) que, por sua vez, terá seu próprio `Spree::PagarmePayment` e sua própria `PagarMe::Transação`.

Essa classe associa um pagamento à Transação do Pagar.me, e armazena informações relevantes da Transação para uso posterior do cliente (como URL do boleto).

Colunas
==============================================================

Coluna | Tipo | Default | Descrição
------ | ---- | ------- | ------------
`payment_id` | integer | | ID do `Spree::Payment` ao qual este pagamento está relacionado
`payment_method` | string | | Método de pagamento escolhido pelo cliente. Valores possíveis: `"boleto"` e `"credit_card"`
`transaction_id` | integer | | ID da Transação do Pagar.me (`PagarMe::Transaction`) deste pagamento
`card_hash` | text | | Código identificador expirável do cartão de crédito usado neste pagamento
`state` | string | `pending` | Define a situação em que a Transação se encontra no Pagar.me
`installments` | integer | `0` | Quantidade de parcelamentos selecionado pelo cliente (apenas pagamento por cartão)
`boleto_url` | string | | URL de acesso ao boleto associado a este pagamento
`boleto_barcode` | string | | Sequência numérica do código de barra do boleto deste pagamento
`postback` | string | | URL de postback do pedido
`charge_amount` | decimal | `0.0` | Valor cobrado no pagamento (obrigatório)

Métodos das Instâncias
==============================================================
### transaction *(create_if_nil = false)*
- **Parâmetros:**
 1. **(boolean) create_if_nil:** *(opcional)* cria uma Transação no Pagar.me se `self.transaction_id.nil?`?
- **Retorna:**
 - (objeto) `PagarMe::Transaction`
- **Descrição:** Esse método retorna a Transação do Pagar.me relativo a este pagamento. Caso o `transaction_id` deste pagamento não esteja definido e o parâmetro `create_if_nil` for `true`, é criada uma nova Transação no Pagar.me (passando os dados do pagamento e do pedido na requisição) que será retornada pelo método.

### update_state
- **Retorna:**
 - (boolean) `true` se o pagamento tiver sido atualizado com os dados da Transação com sucesso
- **Descrição:** ??

### boleto_expiration_date
- **Retorna:**
 - (datetime) data de validade do boleto
- **Descrição:** ??

### within_expiration_date?
- **Retorna:**
 - (boolean) `true` de o boleto ainda está válido
- **Descrição:** ??

### process! *(checkout = 0)*
- **Parâmetros:**
 1. **(integer) checkout:** *(deprecado)* variável não está sendo usada
- **Retorna:**
 - (objeto) `ActiveMerchant::Billing::Response`
- **Descrição:** ??

Métodos Privados das Instâncias
==============================================================

### next_business_day *(date)*
- **Parâmetros:**
 1. **(date) date:** data a partir do qual se buscará o dia útil seguinte
- **Retorna:**
 - (date) próximo dia útil depois da data passada como parâmetro
- **Descrição:** obtém a data útil seguinte à data passada como parâmetro

### skip_weekends *(date, inc)*
- **Parâmetros:**
 1. **(date) date:** data a partir do qual se buscará o dia útil seguinte
 2. **(integer) inc:** quantidades de dias a se incrementar ao `date`
- **Retorna:**
 - (date) próximo dia útil depois da data passada como parâmetro
- **Descrição:** método auxiliar ao `next_business_day`, que soma `inc` dia(s) à data `date`, somando mais `inc` dia(s) se o novo dia for sábado ou domingo.