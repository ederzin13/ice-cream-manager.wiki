# Sistema para gerenciamento de pedidos de sorvete e empréstimo de carrinhos para eventos

Uma sorveteria da cidade fornece o serviço de empréstimo de carrinhos de sorvete. Funciona da seguinte maneira:

- Na compra de pelo menos 150 PICOLÉS, o cliente pode pegar um carrinho emprestado.
- O empréstimo não tem custo, portanto o cliente paga apenas o valor dos picolés.
- Caso seja necessário frete, é cobrada uma taxa de R$40,00 para levar e buscar o carrinho. Do contrário, o cliente se responsabiliza pelo leva e traz.

Nessa sorveteria, não existe um fluxo para gestão desses pedidos. Como são poucos funcionários e a demanda por pedidos com grandes quantidades de picolés aumenta a cada ano, dificuldades começam a surgir:

- Falta de documentação dos pedidos;
- Falta de clareza quanto a disponibilidade de carrinhos de sorvete para empréstimo;
- Falhas de comunicação entre funcionários e com os clientes;
- Perdas ou trocas erroneas de dados durante a separação dos pedidos;

O desenvolvimento de um sistema para a gestão do fluxo desses pedidos pode ser de grande ajuda para otimizar as atividades da sorveteria durante as temporadas, garantindo acesso às informações relevantes para cada pedido.

## O sistema

O objetivo do sistema é organizar os empréstimos de carrinhos de forma compreensível, fornecendo informações do tipo: datas (entrega e retirada), produtos, necessidade de frete, valores, endereço para entrega, etc.

O cliente, logado no sistema, poderá criar pedidos, assim como editá-los, visualizá-los e deletá-los.

O funcionário, logado como administrador, poderá realizar as mesmas operações em outras áreas do sistema, podendo cadastrar produtos, cupons de desconto e carrinhos de sorvete.

# Requisitos funcionais

## Perfis de usuário

- **Cliente**: Usuário final que utiliza o sistema para realizar compras de sorvetes e agendar empréstimos de carrinhos.
- **Administrador**: Funcionário ou gestor da sorveteria que possui controle total sobre o sistema.

## Lista de requisitos funcionais (RF)

### 1. Módulo de usuários e autenticação

- **RF01 - Cadastro de cliente:** O sistema deve permitir que novos clientes criem uma conta fornecendo dados básicos (nome, telefone, endereço, e-mail e senha).
- **RF02 - Autenticação (Login):** O sistema deve permitir que clientes e administradores façam login utilizando e-mail e senha.
- **RF03 - Gestão de usuários (Admin):** O sistema deve fornecer ao administrador um CRUD (Criar, Ler, Atualizar, Deletar) completo para gerenciar todos os usuários cadastrados (clientes e outros administradores).

### 2. Módulo de produtos e estoque (Admin)

- **RF04 - Gestão de produtos:** O administrador deve poder gerenciar (CRUD completo) os produtos disponíveis na sorveteria (ex: picolés), incluindo informações como nome, descrição, categoria, preço unitário e imagem.
- **RF05 - Gestão de carrinhos:** O administrador deve poder gerenciar (CRUD completo) o cadastro e a disponibilidade dos carrinhos de sorvete.

### 3. Módulo de pedidos e empréstimos de carrinhos

- **RF06 - Criação de pedido:** O sistema deve permitir que um cliente logado crie um novo pedido, selecionando os produtos desejados e suas respectivas quantidades.
- **RF07 - Solicitação de carrinho:** O sistema deve apresentar a opção de incluir um carrinho de sorvete no pedido que, se não passar na validação da regra de empréstimo, adicionará o valor de R$40,00 ao total do pedido.
- **RF08 - Validação da regra de empréstimo:** O sistema só deve habilitar a opção de empréstimo de carrinho se o carrinho estiver disponível e a quantidade total de **picolés** no pedido for **igual ou superior a 150 unidades**. O custo do carrinho em si deve constar como R$ 0,00.
- **RF09 - Agendamento de datas:** Ao solicitar um carrinho, o sistema deve exigir que o cliente informe a data e hora de início (retirada/entrega) e a data e hora de término (devolução) do empréstimo, que pode ter a duração máxima de 72 horas.
- **RF10 - Opção de logística (leva e traz):** O sistema deve permitir que o cliente indique se será o responsável pelo transporte do carrinho ou se precisará de frete da sorveteria.
- **RF11 - Cálculo de frete:** Caso o cliente solicite o frete, o sistema deve adicionar automaticamente uma taxa fixa de R$ 40,00 ao valor total do pedido.
- **RF12 - Definição do endereço de entrega:** Caso seja necessário frete, o cliente deve poder informar o endereço para a entrega do pedido.
- **RF13 - Cálculo do valor total:** O sistema deve calcular o subtotal dos produtos (picolés) e somar com a taxa de frete (se aplicável), exibindo o valor total a ser pago pelo cliente.

### 4. Módulo de acompanhamento e gestão de pedidos

- **RF14 - Histórico do cliente:** O cliente deve poder visualizar uma lista com todo o seu histórico de pedidos e os detalhes de cada um (datas de empréstimo, produtos, necessidade de frete e valor total).
- **RF15 - Gestão global de pedidos (Admin):** O administrador deve ter acesso irrestrito a todos os pedidos do sistema (CRUD completo), permitindo correções de dados se o cliente cometer algum erro ou em caso de exceções.
- **RF16 - Controle de status:** O sistema deve permitir que o administrador altere o status de um pedido (ex: Pendente, Confirmado, Em Separação, Entregue, Concluído, Cancelado), garantindo um fluxo de trabalho claro e evitando falhas de comunicação.

# Requisitos não funcionais

 Segurança, compatibilidade, confiabilidade e disponibilidade, usabilidade…

### 1. Compatibilidade

- **RNF01** **- Sistema WebApp:** O sistema deve ser acessível através de uma página web responsiva (Desktop e Mobile).

### 2. Segurança

- **RNF02 - Criptografia de senhas e e-mail:** As senhas e endereços de e-mail devem ser criptografados antes de serem armazenados.
- **RNF03 - Controle de acesso:** O usuário final não deve ter acesso às funções do administrador (cadastro e edição de produtos, por exemplo).
- **RNF04 - Recuperação de senha:** O sistema deve permitir que clientes ou funcionários consigam trocar de senha preenchendo o email cadastrado e mandando um link para trocar de senha.

### 3. Desempenho

- **RNF05 - Tempo de resposta:** O sistema deve realizar a criação de usuário ou realizar o login em até 2 segundos
- **RNF06 - Tamanho das imagens:** O sistema deve receber imagens com tamanhos de no máximo 5MB de cada picolé.

### 4. Disponibilidade

- **RNF07 - Sistema acessível 24 horas:** O servidor deve ficar rodando a todo momento, especialmente durante a temporada, permitindo que os usuários o acessem em qualquer horário.

### 5. Usabilidade

- **RNF08 -  Mensagens de feedback:** O sistema deve mostrar mensagens (confirmação, falta de dados, edição) para ações executadas pelo usuário durante a criação de pedidos. O mesmo vale para as ações do administrador.
- **RNF09 - Interface em português:** Todo o texto do sistema deve estar escrito em português do Brasil.

# Requisitos técnicos

O sistema será desenvolvido em ambiente Docker, utilizando PHP para o Back-end e MySql para o banco de dados. No Front-end, será utilizado o Tailwind.
