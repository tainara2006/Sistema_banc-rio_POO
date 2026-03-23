A aplicação simula operações bancárias básicas, organizando os dados em classes para melhorar a estrutura, legibilidade e manutenção do código.

Funcionalidades
Cadastro de clientes (Pessoa Física)
Criação de contas correntes
Depósito e saque com validações
Exibição de extrato com histórico de transações
Listagem de clientes e contas
Estrutura do Sistema

O sistema foi modelado utilizando classes que representam entidades do domínio bancário:

Cliente → responsável por gerenciar contas e realizar transações
PessoaFisica → especialização de cliente
Conta / ContaCorrente → controle de saldo e regras de saque
Transacao (abstrata) → base para operações financeiras
Deposito / Saque → implementações de transações
Historico → registro das movimentações
