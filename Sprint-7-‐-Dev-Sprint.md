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
      1. O rececionista executa login.<br>
      2. O rececionista acede à secção de aprovação de pedidos de estadia.<br>
      3. O sistema apresenta os pedidos pendentes de aprovação, mostrando informações como período desejado e tipo de estadia.<br>
      4. O rececionista analisa os detalhes do pedido.<br>
      5. O rececionista aprova o pedido de estadia.<br>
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

**5.1a Aprovação Rápida de Pedidos:**
Como administrador da residência, desejo poder aprovar pedidos de estadia de forma eficiente na plataforma, garantindo um processo rápido e sem complicações, para otimizar a gestão das ocupações.

**5.1b Notificação de Pedidos Pendentes:**
Como administrador da residência, gostaria de receber notificações sobre pedidos de estadia pendentes de aprovação, para poder analisar e aprovar rapidamente, contribuindo para uma resposta ágil aos alunos.

**5.1c Revisão Detalhada de Pedidos:**
Como administrador da residência, quero poder visualizar detalhes específicos de cada pedido de estadia, incluindo informações como período desejado e tipo de estadia, para uma análise aprofundada antes da aprovação.

**5.1d Registo Detalhado de Aprovações:**
Como administrador da residência, desejo que o sistema registe de forma detalhada todas as aprovações de pedidos de estadia, gerando números de referência para rastreabilidade e registro eficiente.


### Testes de Aceitação para US5.1a

 **1. Teste de Aprovação Bem-Sucedida:**
   * Administrador executa o login na plataforma.
   * Administrador acede à secção de aprovação de pedidos de estadia.
   * Sistema apresenta os pedidos pendentes de aprovação.
   * Administrador aprova um pedido de estadia.
   * Verificar se o sistema regista corretamente a aprovação, gerando um número de referência.
   * Administrador recebe uma notificação de confirmação da aprovação do pedido.

 **2. Teste de Notificação de Pedidos Pendentes:**
   * Administrador executa o login na plataforma.
   * Administrador recebe uma notificação sobre pedidos de estadia pendentes.
   * Administrador acede à secção de aprovação de pedidos de estadia.
   * Verificar se a lista de pedidos pendentes está disponível para análise.
   * Administrador aprova um pedido de estadia.
   * Verificar se o sistema regista corretamente a aprovação, gerando um número de referência.

 **3. Teste de Revisão Detalhada de Pedidos:**
   * Administrador executa o login na plataforma.
   * Administrador acede à secção de aprovação de pedidos de estadia.
   * Sistema apresenta detalhes específicos de um pedido de estadia.
   * Administrador analisa as informações, como período desejado e tipo de estadia.
   * Administrador aprova o pedido.
   * Verificar se o sistema regista corretamente a aprovação, gerando um número de referência.

 **4. Teste de Registo Detalhado de Aprovações:**
   * Administrador executa o login na plataforma.
   * Administrador acede à secção de histórico de aprovações.
   * Sistema exibe uma lista detalhada de todas as aprovações anteriores.
   * Administrador verifica se as informações são precisas, incluindo números de referência.
   * Administrador aprova um novo pedido de estadia.
   * Verificar se o sistema regista corretamente a nova aprovação, gerando um número de referência adicional.


## Use case: Atualiza disponibilidade dos quartos (UC1.05)

### Narrativa de C1.05

<table border="1">
  <tr>
    <th>Fluxo Principal:</th>
    <th>Fluxos Alternativos:</th>
  </tr>
  <tr>
    <td>
      1. O rececionista executa login.<br>
      2. O rececionista acede à secção de atualização de disponibilidade dos quartos.<br>
      3. O sistema exibe a lista de quartos com informações sobre a ocupação e disponibilidade.<br>
      4. O rececionista seleciona um quarto para atualizar a disponibilidade.<br>
      5. O rececionista atualiza a disponibilidade do quarto, indicando se está disponível ou ocupado.<br>
      6. O sistema regista a alteração e atualiza as informações de disponibilidade dos quartos.<br>
    </td>
    <td>
      B1: Se o rececionista tentar aceder sem autenticação, o sistema redireciona para a página de login.<br>
      B2: Em caso de falha na atualização da disponibilidade, o sistema exibe uma mensagem de erro e oferece opções de correção.<br>
      B3: Se o rececionista selecionar um quarto que não existe, o sistema informa sobre a seleção inválida.<br>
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

  ### Mockup para UC1.02
  Aprova os pedidos de estadias
  ![UC1.02](Mockuo UC1.02.png)

  ### Mockup para UC1.05
 Atualiza disponibilidade dos quartos
![UC1.05](<Mockup UC1.05.png>)

  ## Diagrama de Sequência para UC1.02
![image](https://github.com/pokepark99/repo_M03/assets/120483565/72d27a40-c6ae-422a-b1fd-b7ff8ceb8c27)


  ## Diagrama de Classes Completo
  ![Diagrama de classes](<Dig.Classes completo.png>)