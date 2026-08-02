# Estrutura do Banco de Dados

 - O banco de dados do sistema LojEtec foi desenvolvido para armazenar e gerenciar todas as informações necessárias para o funcionamento do sistema de controle de estoque da loja de informática. A estrutura foi projetada para garantir integridade dos dados, facilitar consultas e permitir futuras expansões do sistema.
 
# Tabelas: 

 **Usuário**
- id_usuario (PK)
- nome
- cpf
- email
- telefone
- usuario
- senha
- nivel_acesso
- status
- data_cadastro
------------------------------------------
 **Categoria**
- id_categoria (PK)
- nome_categoria
- descricao
- Fornecedor
- id_fornecedor (PK)
- razao_social
- nome_fantasia
- cnpj
- telefone
- email
- endereco
- cidade
- estado
- cep
- status
--------------------------
 **Produto**
- id_produto (PK)
- nome
- descricao
- codigo_barras
- preco_custo
- preco_venda
- quantidade
- estoque_minimo
- estoque_maximo
- id_categoria (FK)
- id_fornecedor (FK)
- status
----------------------------
 **Movimentação de Estoque**
- id_movimentacao (PK)
- tipo_movimentacao
- quantidade
- data_movimentacao
- observacao
- id_produto (FK)
- id_usuario (FK)
-------------------------------
 **Solicitação de Compra**
- id_solicitacao (PK)
- data_solicitacao
- status
- id_usuario (FK)
- id_fornecedor (FK)
-----------------------------
 **Item Solicitado**
- id_item (PK)
- id_solicitacao (FK)
- id_produto (FK)
- quantidade
- preco_unitario
- observacao
----------------------------

Relacionamentos:

 - Uma categoria pode possuir vários produtos.
 - Um fornecedor pode fornecer vários produtos.
 - Um produto pertence a apenas uma categoria.
 - Um produto pertence a apenas um fornecedor.
 - Um produto pode possuir diversas movimentações de estoque.
 - Um usuário pode registrar diversas movimentações.
 - Uma solicitação de compra pode conter vários itens.
 - Cada item solicitado pertence a uma única solicitação.
 - Cada item solicitado referencia um único produto.