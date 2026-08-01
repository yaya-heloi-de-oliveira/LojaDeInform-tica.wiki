 # Requisitos Funcionais:

 ## Categorias:
 - Nessa etapa separamos detalhadamente os tipos de requisitos a seguir:
<br>

 # Categorias de Requisitos Funcionais:

 ## Permissões do Sistema: 
  - O sistema LojEtec permite o gerenciamento completo dos produtos e categorias da loja de informática, oferecendo recursos para manter o estoque organizado e atualizado.
  - É possível realizar o cadastro de produtos e categorias, registrando todas as informações necessárias para o controle do estoque. O sistema também permite a edição desses registros, possibilitando a atualização de dados como nome, descrição, preço, quantidade e demais informações sempre que necessário. Além disso, o sistema oferece a funcionalidade de exclusão de produtos e categorias, permitindo remover registros que não serão mais utilizados, mantendo o banco de dados organizado.
  - Para facilitar a localização dos itens cadastrados, o sistema disponibiliza a consulta de produtos por nome, código ou categoria, tornando a busca rápida e eficiente.
  - Cada produto pode ser associado a uma categoria, facilitando sua organização e classificação no estoque, além de ser vinculado a um fornecedor, permitindo identificar sua origem e auxiliar no controle de reposição e compras.

 ## Gerenciamento do Estoque: 
  - O sistema LojEtec permite o gerenciamento completo do estoque da loja de informática, registrando todas as movimentações de entrada e saída de produtos.
  - A cada movimentação realizada, a quantidade disponível é atualizada automaticamente, garantindo que as informações permaneçam corretas. Além disso, o sistema impede a retirada de produtos quando a quantidade em estoque for insuficiente, evitando inconsistências no controle. 
  - Também disponibiliza a funcionalidade de solicitação de compras, auxiliando na reposição de itens quando necessário.

 ## Fornecedores: 
  - O sistema possibilita o cadastro de fornecedores, armazenando as informações necessárias para sua identificação e contato.
  - Permite a edição dos dados cadastrados, garantindo que as informações permaneçam atualizadas, além da exclusão de fornecedores que não possuam mais vínculo com a empresa.

 ## Relatórios: 
  - O sistema disponibiliza relatórios para auxiliar no gerenciamento do estoque. Entre eles, estão a listagem de todos os produtos cadastrados e a identificação de produtos com estoque baixo, permitindo um acompanhamento mais eficiente e facilitando o planejamento da reposição de mercadorias.

 ## Controle de acesso - Logins: 
  - O sistema conta com um controle de acesso baseado em usuários e senhas, permitindo que **funcionários, administradores e fornecedores** realizem login de forma segura. 
  - O acesso é bloqueado quando as credenciais informadas são inválidas. Além disso, o sistema permite o **cadastro de funcionários e administradores**, a **edição das informações dos usuários** e a **ativação ou desativação de contas**, garantindo maior controle sobre os acessos ao sistema.
 
 ## Controle de acesso - Permissões:
  - O sistema LojEtec possui um controle de acesso baseado em níveis de permissão, garantindo que cada usuário tenha acesso apenas às funcionalidades correspondentes ao seu perfil. O sistema é dividido em três níveis de acesso: **Funcionário, Administrador e Fornecedor, proporcionando maior segurança e organização na utilização do sistema**.

 - O perfil Funcionário possui acesso às funcionalidades relacionadas às operações diárias do estoque. Esse usuário pode consultar produtos, registrar entradas e saídas de mercadorias e visualizar os relatórios disponíveis, contribuindo para o controle e acompanhamento das movimentações do estoque. No entanto, não possui permissão para alterar cadastros de produtos ou gerenciar usuários.

 - O perfil Administrador possui acesso completo ao sistema, podendo utilizar todas as funcionalidades disponíveis. Além das permissões do funcionário, é o único perfil autorizado a cadastrar, editar e excluir produtos, bem como **cadastrar, editar, ativar, desativar e excluir usuários**, garantindo o gerenciamento completo das informações e dos acessos ao sistema.

 - O perfil Fornecedor possui acesso restrito às informações relacionadas ao seu próprio cadastro. Esse usuário pode consultar apenas os produtos vinculados ao seu fornecimento e atualizar seus próprios dados cadastrais, não tendo acesso às informações de outros fornecedores nem às funcionalidades administrativas do sistema.








Isso foi feito no dia 27/07/2026.
Últimas mudanças no dia 01/08/2026.
Arquivo sujeito a mudanças