Classe que armazena dados bancários dos usuários recebedores. Eles estão sempre associados a um `PagarMe::BankAccount`, mas nem sempre possuem um Recebedor (`Spree::PagarmeRecipient`).

Métodos das Instâncias
==============================================================

### to_s
- **Retorna:**
 - (string) texto com o resumo dos dados bancários
- **Descrição:** retorna todos os dados bancários (separados por um `'\'`) em uma única String.

### bank_code
- **Retorna:**
 - (string) código do banco
- **Descrição:** é retornado o `code` do `Spree::Bank` ao qual está associado

### complete?
- **Retorna:**
 - (boolean) `true` se todos os dados obrigatórios foram preenchidos
- **Descrição:** verifica se todos os dados obrigatórios foram preenchidos

### get_bank_account
- **Retorna:**
 - (object) `PagarMe::BankAccount`
- **Descrição:** cria um `PagarMe::BankAccount`, se ainda não existir, e retorna sua instância.

Métodos Privados das Instâncias
==============================================================
### update_bank
- **Retorna:**
 - (boolean) `true` se a instância foi associada a um `Spree::Bank` existente
- **Descrição:** busca um `Spree::Bank` pelo nome do banco dos dados bancários e o associa a essa instância.

### update_pagarme_bank_account
- **Retorna:**
 - (object) `PagarMe::BankAccount`
- **Descrição:** se alguma informação relevante tiver sido modificada, essa conta bancária é desassociada do `PagarMe::BankAccount` atual e é associado a um novo `PagarMe::BankAccount` recém criado com dados atualizados.

Callbacks
==============================================================
- **after_update:**
 1. update_bank
 2. update_pagarme_bank_account
- **after_create:**
 1. update_bank
 2. get_bank_account