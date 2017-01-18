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

