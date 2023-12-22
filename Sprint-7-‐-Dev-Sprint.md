# Dev Sprint

## Use case: Aprova os pedidos de estadias (UC1.02)

### Narrativa de C1.02
<table border="1">
  <tr>
    <th>Fluxo Principal:</th>
    <th>Fluxos Alternativos:</th>
  </tr>
  <tr>
    <td>
      1. O aluno executa login.<br>
      2. O aluno acede à secção de aprovação de pedidos de estadia.<br>
      3. O sistema apresenta os pedidos pendentes de aprovação, mostrando informações como período desejado e tipo de estadia.<br>
      4. O aluno analisa os detalhes do pedido.<br>
      5. O aluno aprova o pedido de estadia.<br>
      6. O sistema regista a aprovação, gerando um número de referência.<br>
      7. O aluno recebe uma notificação de confirmação da aprovação do pedido.
    </td>
    <td>
      A1: Em caso de erro durante a aprovação do pedido, o sistema exibe uma mensagem de erro.<br>
      A2: Se um pedido de estadia já estiver aprovado para o mesmo período e tipo, o sistema notifica o aluno sobre a redundância. Sugere revisão ou atualização do pedido existente.<br>
      A3: O aluno tem a opção de cancelar a aprovação antes da confirmação final. O sistema cancela a aprovação e informa o aluno sobre a conclusão da ação.
    </td>
  </tr>
</table>




### Users Stories para UC1.2

**5.1a Consulta detalhes da candidatura e Submissão de Pedido de Estadia:**
Como aluna, desejo poder consultar os detalhes da minha candidatura para acompanhar o processo. Além disso, quero submeter pedidos de estadia na plataforma da residência universitária, garantindo que as informações são corretas e que recebo confirmação da submissão.

**5.1b Atualização de Informações do Pedido de Estadia:**
Como aluna, gostaria de ter a opção de atualizar as informações do meu pedido de estadia após a submissão, assegurando que posso realizar ajustes conforme necessário e que o sistema regista corretamente as atualizações.

**5.1c Notificação de Duplicidade do Pedido:**
Como aluna, quero ser notificada caso um pedido de estadia já exista para o mesmo período e tipo, garantindo que posso rever ou atualizar o pedido existente para evitar redundâncias e facilitar o processo.

**5.1d Cancelamento de Pedido de Estadia:**
Como aluna, desejo ter a opção de cancelar um pedido de estadia antes da confirmação final, para casos de erro ou mudanças de planos. Quero receber confirmação do cancelamento por parte do sistema.



### Testes de Aceitação para US5.1a

 **1. Teste de Submissão Bem-Sucedida**
   * Aluno executa o login na plataforma.
   * Aluno acede à secção de submissão de pedidos de estadia.
   * Aluno fornece as informações necessárias para o pedido de estadia (período, tipo, etc.).
   * Aluno confirma o pedido.
   * Verificar se o sistema regista corretamente o pedido, gerando um número de referência.
   * Aluno recebe uma notificação de confirmação da submissão.

 **2. Teste de Atualização de Informações do Pedido**
   * Aluno executa o login na plataforma.
   * Aluno acede à secção de submissão de pedidos de estadia.
   * Aluno encontra um pedido de estadia previamente submetido.
   * Aluno atualiza informações no pedido (por exemplo, o período desejado).
   * Aluno confirma as atualizações.
   * Verificar se o sistema regista corretamente as atualizações.
   * Aluno recebe uma notificação de confirmação da atualização.

 **3. Teste de Notificação de Redundância**
   * Aluno executa o login na plataforma.
   * Aluno tenta submeter um novo pedido de estadia para o mesmo período e tipo de estadia de um pedido existente.
   * Verificar se o sistema notifica o aluno sobre a redundância.
   * Sistema sugere revisão ou atualização do pedido existente.

 **4. Teste de Cancelamento de Pedido**
   * Aluno executa o login na plataforma.
   * Aluno acede à secção de submissão de pedidos de estadia.
   * Aluno encontra um pedido de estadia previamente submetido.
   * Aluno opta por cancelar o pedido antes da confirmação final.
   * Verificar se o sistema cancela o pedido.
   * Aluno recebe uma notificação de confirmação do cancelamento.



## Use case: Atualiza disponibilidade dos quartos (UC1.05)

### Narrativa de C1.05

<table border="1">
  <tr>
    <th>Fluxo Principal:</th>
    <th>Fluxos Alternativos:</th>
  </tr>
  <tr>
    <td>
      1. O responsável pela gestão de quartos executa login.<br>
      2. O responsável acede à secção de atualização de disponibilidade dos quartos.<br>
      3. O sistema exibe a lista de quartos com informações sobre a ocupação e disponibilidade.<br>
      4. O responsável seleciona um quarto para atualizar a disponibilidade.<br>
      5. O responsável atualiza a disponibilidade do quarto, indicando se está disponível ou ocupado.<br>
      6. O sistema regista a alteração e atualiza as informações de disponibilidade dos quartos.<br>
    </td>
    <td>
      A1: Se o responsável pela gestão de quartos tentar acessar sem autenticação, o sistema redireciona para a página de login.<br>
      A2: Em caso de falha na atualização da disponibilidade, o sistema exibe uma mensagem de erro e oferece opções de correção.<br>
      A3: Se o responsável selecionar um quarto que não existe, o sistema informa sobre a seleção inválida.<br>
    </td>
  </tr>
</table>




### Users Stories para UC1.05

**6.1a Atualização Rápida de Disponibilidade:**
Como responsável pela gestão de quartos, desejo poder atualizar a disponibilidade dos quartos de forma rápida e eficiente na plataforma, garantindo uma gestão ágil e precisa das informações de ocupação.

**6.1b Histórico de Alterações na Disponibilidade:**
Como responsável pela gestão de quartos, quero visualizar um histórico detalhado de alterações na disponibilidade dos quartos ao longo do tempo, possibilitando uma análise completa das mudanças realizadas.

**6.1c Notificações de Quartos Ocupados:**
Como responsável pela gestão de quartos, gostaria de receber notificações automáticas quando um quarto for marcado como ocupado, permitindo uma resposta rápida para consultas ou solicitações.

**6.1d Sincronização Automática com Reservas:**
Como responsável pela gestão de quartos, desejo que as atualizações de disponibilidade estejam automaticamente sincronizadas com as reservas existentes, evitando conflitos e garantindo uma visão consistente do estado dos quartos.



### Testes de Aceitação para US6.1a

**1. Teste de Atualização Rápida de Disponibilidade:**
   * Responsável pela gestão de quartos executa o login na plataforma.
   * Acede à secção de gestão de disponibilidade de quartos.
   * Atualiza a disponibilidade de um quarto específico de forma rápida.
   * Verificar se o sistema regista corretamente a atualização.
   * Recebe uma notificação de confirmação da atualização.

**2. Teste de Histórico de Alterações na Disponibilidade:**
   * Responsável pela gestão de quartos executa login na plataforma.
   * Acede à secção de histórico de disponibilidade de quartos.
   * Visualiza o histórico detalhado de alterações na disponibilidade dos quartos.
   * Verificar se todas as alterações estão registadas e exibidas corretamente.

**3. Teste de Notificações de Quartos Ocupados:**
   * Responsável pela gestão de quartos realiza login na plataforma.
   * Marca um quarto como ocupado na secção de gestão de disponibilidade.
   * Verificar se o sistema emite automaticamente uma notificação de ocupação.
   * Confirma se a notificação é recebida de forma adequada.

**4. Teste de Sincronização Automática com Reservas:**
   * Responsável pela gestão de quartos executa o login na plataforma.
   * Atualiza a disponibilidade de um quarto na secção de gestão.
   * Confirma se a alteração na disponibilidade está automaticamente sincronizada com as reservas existentes.
   * Verificar se não há conflitos entre a disponibilidade atualizada e as reservas.


## Planeamento da Sprint

<table border="1">
  <tr>
    <th>UC</th>
    <th>User Story</th>
    <th>Fluxos</th>
    <th>Estimativa</th>
    <th>7th SB</th>
  </tr>
  <tr>
    <td>C1.02</td>
    <td>5.1a</td>
    <td>FN, A1, A2, A3</td>
    <td>5d</td>
    <td>X</td>
  </tr>
  <tr>
    <td>C1.02</td>
    <td>5.1b</td>
    <td>FN</td>
    <td>3d</td>
    <td></td>
  </tr>
  <tr>
    <td>C1.02</td>
    <td>5.1c</td>
    <td>FN</td>
    <td>2d</td>
    <td></td>
  </tr>
  <tr>
    <td>C1.02</td>
    <td>5.1d</td>
    <td>FN</td>
    <td>3d</td>
    <td></td>
  </tr>
  <tr>
    <td>C1.05</td>
    <td>6.1a</td>
    <td>FN, B1, B2, B3</td>
    <td>6d</td>
    <td>X</td>
  </tr>
  <tr>
    <td>C1.05</td>
    <td>6.1b</td>
    <td>FN</td>
    <td>2d</td>
    <td></td>
  </tr>
  <tr>
    <td>C1.05</td>
    <td>6.1c</td>
    <td>FN</td>
    <td>3d</td>
    <td>X</td>
  </tr>
  <tr>
    <td>C1.05</td>
    <td>6.1d</td>
    <td>FN</td>
    <td>3d</td>
    <td></td>
  </tr>
</table>



  ## Interface Mockups

  ### Mockup para UCx.xx
  [Nome]
  imagem

  ### Mockup para UCx.xx
 [Nome]
 imagem

  ## Diagrama de Sequencia

  ## Diagrama de Classe Completado