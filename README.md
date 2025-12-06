Desafio DIO: Gerador de Carteira Bitcoin HD

Este projeto é a implementação prática de um gerador de carteira Hierárquica Determinística (HD) para Bitcoin, desenvolvido como parte do desafio da DIO.

Funcionalidades

O script gera os três componentes essenciais de uma carteira Bitcoin:
  Seed (Mnemonic):** Sequência de 12 palavras para recuperação.
  Chave Privada:** Usada para gastar os fundos (formato WIF).
  Endereço Público:** Usado para receber os fundos (formato Testnet P2PKH).

Tecnologias Utilizadas

  Node.js
  bip39, bip32
  bitcoinjs-lib

Validação do Endereço (Prova de Funcionamento)

Durante o desenvolvimento, foi encontrado e resolvido um problema de incompatibilidade de versão da biblioteca, que forçava a geração de endereços da Rede de Teste (Testnet).

O endereço gerado pelo código foi testado e validado:**

  Endereço Gerado:** `mn5kYcPpfdUd3CJqjYaMx3rom4p86JQBsi`
  Hash da Transação de Teste (TX ID):** `1c5027ce68e33a1820323bf153a249b8a52b1d3ed912e74c939ec601f3882df4`
  Status:** Saldo de 0.00189878 tBTC recebido com sucesso.

Link da Transação de Comprovação:**
[Ver Transação no Blockstream Testnet Explorer](https://blockstream.info/testnet/tx/1c5027ce68e33a1820323bf153a249b8a52b1d3ed912e74c939ec601f3882df4)

---

Como Rodar o Projeto

1.  Clone este repositório: `git clone https://github.com/danielb215/Desafio-Gerador-Carteira-Bitcoin.git`
2.  Instale as dependências: `npm install bip32 bip39 bitcoinjs-lib`
3.  Execute o arquivo: `node src/createWallet.js`
