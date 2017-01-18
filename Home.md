Implementação do [Pagar.me](https://pagar.me/) Payment à plataforma do [Spree Commerce](https://spreecommerce.com/). Além do Gateway, também implementamos o pagamento com Split (configurável). Utilizamos a [GEM pagarme-ruby](https://github.com/pagarme/pagarme-ruby).

Criamos essa gem para a nossa aplicação, mas disponibilizamos aqui para quem tiver interesse. Não implementamos todos os componentes que o Pagar.me disponibiliza, apenas as funcionalidades básicas como o Gateway e o Split (e seus componentes relacionados)...

Componentes implementados:

- [x] Gateway
- [x] Transações
- [ ] Cartões
- [ ] Planos
- [ ] Assinaturas
- [x] POSTbak
- [x] Recebíveis
- [x] Saldo
- [x] Operações de Saldo
- [x] Contas bancárias
- [x] Recebedores
- [ ] Antecipações
- [x] Regras do Split
- [x] Transferências
- [ ] Clientes
- [ ] Buscas avançadas
- [ ] Códigos postais
- [ ] Erros
- [ ] Análises antifraude
- [ ] Usuário

## Instalação:

Clone este repositório e adicione a seguinte linha ao seu Gemfile:

```ruby
gem 'spree_pagarme_payment', github: 'SEU_REPOSITORIO/spree_pagarme_payment',
```

Execute os comandos:

    $ bundle install
    $ rails g spree_pagarme_payment:install

## Configuração:

1. Adicione as seguintes variáveis de ambiente:

```ruby
# Admin emails to receive error payment messages
ENV['ADMIN_EMAILS'] = "spree@example.com,spree@google.com"

# Pagarme keys
ENV['PAGARME_API_KEY'] = "YOUR_API_KEY_HERE"
ENV['PAGARME_CRYPTKEY'] = "YOUR_ENCRYPTION_KEY_HERE"
```

2. Crie um novo Payment Method:

Nome     | Coluna       | Valor                                
-------- | ------------ | -------------------------------------
Nome     | `name`       | `"Pagar.me"`
Provedor | `type`       | `Spree::PaymentMethod::PagarmeMethod`
Mostrar  | `display_on` | `Ambos` ou `Front End`
Ativo    | `active`     | Sim (`true`)

Para este método de pagamento, a captura é sempre automática, sem levar em conta a sua configuração.

## Opções:

No método de pagamento "Pagar.me" (criado no passo 2 da seção anterior), depois ter salvado pelo menos uma vez após ter definido o Provedor, aparecerão as preferências do método:

Opção           | Tipo    | Default | Descrição
--------------- | ------- | ------- | ---------------------------------------------------
auto_split      | boolean | true    | Usa ou não as regras de split dos `Spree::LineItem`
transfer_fee    | decimal | 3.67    | Valor padrão de TED/DOC de cada transferência
use_boleto      | boolean | true    | Permitir pagamento por boleto
use_credit_cart | boolean | true    | Permitir pagamento por cartão de crédito

