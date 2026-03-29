📦 Projeto Conceitual de Banco de Dados – E-commerce

Este projeto apresenta um modelo conceitual refinado para um sistema de e-commerce, desenvolvido com base nos princípios de modelagem de banco de dados. O diagrama foi criado utilizando a ferramenta Draw.io e está disponível neste repositório.

🔍 Escopo do Modelo

O modelo contempla os seguintes requisitos:

- Cliente PF e PJ: Uma conta pode ser de Pessoa Física (CPF) ou Pessoa Jurídica (CNPJ), mas não pode conter ambas as informações.
- Pagamento: Cada conta pode cadastrar múltiplas formas de pagamento (cartão, boleto, pix).
- Entrega: Cada pedido possui uma entrega vinculada, com atributos de status e código de rastreio.

🧩 Entidades e Relacionamentos

- Cliente PF: CPF, Nome  
- Cliente PJ: CNPJ, Razão Social  
- Conta: Relaciona-se com Cliente PF ou PJ  
- Pagamento: Multivalorado, vinculado à Conta  
- Pedido: Associado à Conta  
- Entrega: Associada ao Pedido, com status e código de rastreio  
- Produto: Vinculado ao Pedido  

📌 Diagrama Conceitual

Você pode visualizar o diagrama abaixo ou abrir o arquivo .drawio para edição:
