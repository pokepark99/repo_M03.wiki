# Dev Sprint

### Narrativas, Users stories e Testes de Aceitação

#### Narrativa: Gere Check-In e Check-Out (C1.04)
<table border="1">
  <tr>
    <td><strong>Fluxo Normal:</strong><br>
      1. O aluno realiza o check-in ao chegar à residência, indicando sua presença.<br>
      2. O sistema regista o check-in, atualizando o status do aluno para presente na residência.<br>
      3. Durante a estadia, o aluno pode consultar o seu status de check-in a qualquer momento.<br>
      4. Ao sair da residência, o aluno realiza o check-out, indicando sua partida.<br>
      5. O sistema regista o check-out, atualizando o status do aluno para ausente na residência.</td>
    <td><strong>Fluxos Alternativos:</strong><br>
      A1. Se o aluno não realizar o check-in no prazo estipulado, o sistema notifica sobre a ausência de registo.<br>
      A2. Em caso de erro no processo de check-in ou check-out, o sistema exibe uma mensagem de erro e oferece opções de correção.</td>
  </tr>
</table>

### Users stories for UC1.04

Como aluno residente na universidade, desejo realizar o check-in e check-out de forma rápida e eficiente para informar a minha presença ou saída da residência.

### Testes de Aceitação para US1.04

* **1. Teste de Check-In Bem-Sucedido:**
   - Eu acedo à plataforma.
   - Escolho realizar o check-in.
   - O sistema regista meu check-in com sucesso.
   - O status é atualizado para "presente".
  
* **2. Teste de Consulta de Status:**
   - Durante minha estadia, verifico o status de check-in.
   - O sistema exibe corretamente que estou "presente" na residência.

* **3. Teste de Check-Out Bem-Sucedido:**
   - Eu, como aluno, realizo o check-out ao sair da residência.
   - O sistema regista meu check-out com sucesso.
   - O status é atualizado para "ausente".

* **4. Teste de Notificação de Ausência de Check-In:**
   - Não realizo o check-in no prazo estipulado.
   - Recebo uma notificação informando sobre a ausência de registo.

* **5. Teste de Tratamento de Erro durante Check-In ou Check-Out:**
   - Ao tentar realizar o check-in ou check-out com dados inválidos, o sistema exibe uma mensagem de erro.
   - Oferece opções para corrigir os dados e concluir a operação com sucesso.



### Narrativa: Faz pedidos de estadias C1.07

#### Faz Pedidos de Estadias (C1.07)
<table border="1">
  <tr>
    <th>Fluxo Normal:</th>
    <th>Fluxos Alternativos: </th>
  </tr>
  <tr>
    <td>
      1. O aluno acede à funcionalidade de fazer pedidos de estadia na plataforma.<br>
      2. O sistema guia o aluno na criação do pedido, selecionando o período e tipo de estadia.<br>
      3. O aluno confirma o pedido e recebe uma notificação automática de sucesso.</td>
    <td>
      A1. Se o aluno tentar fazer um pedido sem login, o sistema redireciona-o para a autenticação.<br>
      A2. Em caso de falha no processamento do pedido, o sistema notifica o aluno sobre o problema.</td>
  </tr>
</table>

### Users stories for UC1.07

Como aluno, eu quero poder fazer pedidos de estadia de forma fácil e rápida, recebendo notificações sobre o status do meu pedido.

### Testes de Aceitação para US1.07

* **- Cenário: Aluno faz um pedido de estadia com dados válidos.**
     1. Aluno faz login.
     2. Aluno acede à secção de pedidos de estadia.
     3. Aluno preenche os detalhes do pedido.
     4. Verificar se o sistema regista corretamente o pedido.
     5. Verificar se o aluno recebe uma notificação sobre o status do pedido.


#### Faz Pagamentos Mensais (C1.09)
<table border="1">
  <tr>
    <th>Fluxo Normal:</th>
    <th>Fluxos Alternativos: </th>
  </tr>
  <tr>
    <td>
      1. O aluno acede à secção de pagamentos mensais na plataforma.<br>
      2. O sistema exibe os detalhes dos pagamentos mensais do aluno, incluindo valores e datas.<br>
      3. O aluno realiza o pagamento mensal conforme as instruções fornecidas pelo sistema.<br>
      4. O sistema regista o pagamento e atualiza as informações de pagamento do aluno.</td>
    <td>
      A1. Se o aluno não tiver pagamentos mensais pendentes, o sistema informa que não há pagamentos a serem feitos.<br>
      A2. Em caso de erro no acesso ou no processo de pagamento, o sistema exibe uma mensagem de erro e oferece opções de recuperação.</td>
  </tr>

