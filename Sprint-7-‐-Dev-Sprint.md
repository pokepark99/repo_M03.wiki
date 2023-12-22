# Dev Sprint

## Use case: Submissão de Pedido de Estadia (UC1.02)

### Narrativa de C1.02
<table border="1">
  <tr>
    <th>Fluxo Principal:</th>
    <th>Fluxos Alternativos:</th>
  </tr>
  <tr>
    <td>
      1. O aluno executa login.<br>
      2. O aluno acede à secção de submissão de pedidos de estadia.<br>
      3. O sistema orienta o aluno na criação do pedido, solicitando informações tal como o período desejado e o tipo de estadia.<br>
      4. O aluno confirma o pedido.<br>
      5. O sistema regista o pedido de estadia do aluno, gerando um número de referência.<br>
      6. O aluno recebe uma notificação de confirmação de submissão do pedido.
    </td>
    <td>
      A1: Em caso de erro durante a submissão do pedido, o sistema exibe uma mensagem de erro.<br>
      A2: Se um pedido de estadia já existir para o mesmo período e tipo, o sistema notifica o aluno sobre a redundância. Sugere revisão ou atualização do pedido existente.<br>
      A3: O aluno tem a opção de cancelar o pedido antes da confirmação final. O sistema cancela o pedido e informa o aluno sobre a conclusão da ação.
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



## Use case: Realiza Check-In e Check-Out (UC1.05)

### Narrativa de C1.05
<table border="1">
  <tr>
    <th>Fluxo Principal:</th>
    <th>Fluxos Alternativos:</th>
  </tr>
  <tr>
    <td>
      1. O aluno executa o login na plataforma da residência universitária.<br>
      2. O aluno acede à secção de check-in/check-out.<br>
      3. O sistema exibe as opções para realizar check-in ou check-out.<br>
      4. O aluno seleciona a opção desejada (check-in ou check-out).<br>
      5. Em caso de check-in, o sistema regista a entrada do aluno na residência e atualiza o seu status para "presente".<br>
      6. Em caso de check-out, o sistema regista a saída do aluno da residência e atualiza o seu status para "ausente".<br>
      7. O aluno recebe uma notificação de confirmação após a conclusão bem-sucedida do check-in ou check-out.
    </td>
    <td>
      A1: Se o aluno não realizar o check-in dentro do prazo estipulado, o sistema notifica sobre a ausência de registo.<br>
      A2: Em caso de erro durante o processo de check-in ou check-out, o sistema exibe uma mensagem de erro e oferece opções de correção.<br>
      A3: Se o aluno tentar realizar check-out sem ter realizado previamente o check-in, o sistema notifica sobre a ordem incorreta das operações e sugere realizar primeiro o check-in.<br>
      A4: Se o aluno ficar ausente por um período prolongado, o sistema pode enviar uma notificação para lembrá-lo de realizar o check-out e oferecer opções de extensão do período de estadia, se necessário.
    </td>
  </tr>
</table>



### Users Stories para UC1.05

**6.1a Registo de Check-in Eficiente:**
    Como aluna, desejo realizar o check-in de forma eficiente na plataforma da residência universitária para garantir um processo rápido e sem complicações.
   
**6.1b Notificação de Ausência Prolongada:**
    Como aluna, gostaria de receber notificações se esquecer de realizar o check-out dentro do prazo estipulado, para evitar inconvenientes relacionados à minha ausência prolongada.

**6.1c Correção de Erros no Check-out:**
    Como aluna, quero poder corrigir erros durante o processo de check-out, caso ocorram, garantindo que as informações sobre a minha presença na residência estejam sempre precisas.

**6.1d Extensão de Período de Estadia:**
    Como aluna, desejo receber notificações sobre a necessidade de realizar o check-out e, se necessário, estender o meu período de estadia diretamente na plataforma, proporcionando maior flexibilidade.



### Testes de Aceitação para US6.1a

 **1. Teste de Check-in Bem-Sucedido:**
   * Aluna executa o login.
   * Aluna acede à secção de check-in na plataforma.
   * Aluna realiza o check-in, indicando a sua presença na residência.
   * Verificar se o sistema regista corretamente o check-in.
   * Confirmar se a atualização do status de presença da aluna é refletida.

 **2. Teste de Check-in com Erro:**
   * Aluna executa o login.
   * Aluna acede à secção de check-in.
   * Durante o processo de check-in, ocorre um erro.
   * Verificar se o sistema exibe uma mensagem de erro.
   * Oferecer opções de correção e de voltar a testar o check-in.

 **3. Teste de Check-in sem Login:**
   * Aluna não autenticada tenta realizar o check-in.
   * Verificar se o sistema redireciona para a página de login.
   * Confirmar que o check-in não é permitido sem autenticação.


## Planeamento da Sprint

<table border="1">
  <tr>
    <th>UC</th>
    <th>User Story</th>
    <th>Fluxos</th>
    <th>Estimativa</th>
    <th> 7th SB</th>
  </tr>
  <tr>
    <td>C1.02</td>
    <td>5.1a</td>
    <td>FN, A1, A2, A3</td>
    <td>5d</td>
    <td> </td>
  </tr>
  <tr>
    <td>C1.02</td>
    <td>5.1b</td>
    <td>FN</td>
    <td>3d</td>
    <td> </td>
  </tr>
  <tr>
    <td>C1.02</td>
    <td>5.1c</td>
    <td>FN</td>
    <td>2d</td>
    <td> </td>
  </tr>
  <tr>
    <td>C1.02</td>
    <td>5.1d</td>
    <td>FN</td>
    <td>3d</td>
    <td> </td>
  </tr>
  <tr>
    <td>C1.05</td>
    <td>6.1a</td>
    <td>FN, B1, B2, B3</td>
    <td>6d</td>
    <td> </td>
  </tr>
  <tr>
    <td>C1.05</td>
    <td>6.1b</td>
    <td>FN</td>
    <td>2d</td>
    <td> </td>
  </tr>
  <tr>
    <td>C1.05</td>
    <td>6.1c</td>
    <td>FN</td>
    <td>3d</td>
    <td> </td>
  </tr>
  <tr>
    <td>C1.05</td>
    <td>6.1d</td>
    <td>FN</td>
    <td>3d</td>
    <td> </td>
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