# Dev Sprint

## Use case: Consulta detalhes da candidatura (UC1.01)

### Narrativa de C1.01
<table border="1">
  <tr>
    <th>Fluxo Principal:</th>
    <th>Fluxos Alternativos:</th>
  </tr>
  <tr>
    <td>
      1. O aluno executa login.<br>
      2. O aluno acede à secção dos detalhes da candidatura.<br>
      3. O sistema exibe os detalhes da candidatura do aluno.<br>
      4. O aluno tem a opção de atualizar as informações da candidatura, se necessário.<br>
      5. O aluno pode aceder à secção de histórico da candidatura para visualizar as alterações ao longo do tempo.
    </td>
    <td>
      A1: Se não houver candidatura registada, o sistema informa que não há candidatura disponível.<br>
      A2: Se um utilizador não autenticado tentar aceder à secção de detalhes da candidatura, o sistema redireciona para a página de login.
    </td>
  </tr>
</table>


### Users Stories para UC1.01

**US3.1a** Como aluna, desejo poder consultar os detalhes da minha candidatura para acompanhar o processo, garantindo que, ao visualizar os detalhes, possa verificar informações corretas, atualizar os dados quando necessário e aceder ao histórico de alterações.

**US3.1b** Como aluna, desejo poder visualizar o status da minha candidatura de forma rápida e clara, para acompanhar o andamento do processo, sem a necessidade de aceder a detalhes específicos.

**US3.1c** Como aluna, quero receber notificações automáticas quando houver atualizações importantes no status da minha candidatura, para estar sempre informada sobre mudanças relevantes.

**US3.1d** Como aluna, gostaria de poder solicitar alterações nos dados da minha candidatura diretamente pela plataforma, para garantir que as informações estejam sempre atualizadas e precisas.


### Testes de Aceitação para US3.1a

 **1. Teste de Visualização de Detalhes de Candidatura:**
   * Aluno executa login.
   * Aluno acede a secção de detalhes da candidatura.
   * Verificar se os detalhes da candidatura são exibidos corretamente.

 **2. Teste de Mensagem sem Candidatura Registada:**
   * Aluno executa login.
   * Aluno tenta aceder à secção de detalhes da candidatura.
   * Verificar se é exibida uma mensagem informando que o aluno não tem candidatura registada.

 **3. Teste de Acesso Não Autorizado:**
   * Utilizador não autenticado tenta aceder à secção de detalhes da candidatura.
   * Verificar se é redirecionado para a página de login.

 **4. Teste de Atualização de Detalhes da Candidatura:**
   * Aluno executa login.
   * Aluno acede à secção de detalhes da candidatura.
   * Aluno atualiza informações na candidatura.
   * Verificar se as informações são atualizadas corretamente.

 **5. Teste de Visualização de Histórico de Candidatura:**
   * Aluno executa login.
   * Aluno acede à secção de histórico da candidatura.
   * Verificar se o histórico da candidatura é exibido corretamente.


## Use case: Faz pagamentos mensais (UC1.09)

### Narrativa de C1.09
<table border="1">
  <tr>
    <th>Fluxo Normal:</th>
    <th>Fluxos Alternativos:</th>
  </tr>
  <tr>
    <td>
      1. O aluno acede à secção de pagamentos mensais na plataforma.<br>
      2. O sistema exibe os detalhes dos pagamentos mensais do aluno, incluindo valores e datas.<br>
      3. O aluno realiza o pagamento mensal conforme as instruções fornecidas pelo sistema.<br>
      4. O sistema regista o pagamento e atualiza as informações de pagamento do aluno.
    </td>
    <td>
      B1. Se o aluno não tiver pagamentos mensais pendentes, o sistema informa que não há pagamentos a serem feitos.<br>
      B2. Em caso de erro no acesso ou no processo de pagamento, o sistema exibe uma mensagem de erro e oferece opções de recuperação.
    </td>
  </tr>
</table>


### Users Stories para UC1.09

**US4.1a** Como aluna, gostaria de aceder facilmente à secção de pagamentos mensais na plataforma da residência universitária, para que eu possa verificar os detalhes dos meus pagamentos mensais, incluindo valores e datas, e assim, realizar o pagamento mensal de forma eficiente e sem complicações.

**US4.1b** Como aluna, desejo receber lembretes automáticos sobre o vencimento dos pagamentos mensais, para evitar atrasos e garantir que eu cumpra as datas de pagamento estabelecidas.

**US4.1c** Como aluna, quero poder escolher entre diferentes métodos de pagamento na plataforma de pagamentos mensais, proporcionando flexibilidade e conveniência no processo de pagamento das mensalidades.

**US4.1d** Como aluna, gostaria de ter acesso a um histórico detalhado dos meus pagamentos mensais anteriores na plataforma, para poder acompanhar e verificar todas as transações realizadas ao longo do tempo.


### Testes de Aceitação para US4.1a

 **1. Teste de Visualização de Detalhes de Pagamentos Mensais:**
   * O aluno executa login.
   * O aluno acede à secção de pagamentos mensais na plataforma.
   * Verificar se os detalhes dos pagamentos mensais, incluindo valores e datas, são exibidos corretamente.

 **2. Teste de Pagamento Mensal Bem-Sucedido:**
   * O aluno executa login.
   * O aluno acede à secção de pagamentos mensais na plataforma.
   * O aluno realiza o pagamento mensal conforme as instruções fornecidas pelo sistema.
   * Verificar se o sistema regista o pagamento corretamente e atualiza as informações de pagamento do aluno.

 **3. Teste de Mensagem sem Pagamentos Pendentes:**
   * O aluno executa login.
   * O aluno acede à secção de pagamentos mensais na plataforma.
   * Verificar se o sistema informa que não há pagamentos mensais pendentes, caso não haja.

 **4. Teste de Recuperação de Erro no Acesso:**
   * O aluno não autenticado tenta aceder à secção de pagamentos mensais.
   * Verificar se o sistema exibe uma mensagem de erro apropriada e oferece opções de recuperação.

 **5. Teste de Recuperação de Erro no Processo de Pagamento:**
   * O aluno executa login.
   * O aluno acede à secção de pagamentos mensais na plataforma.
   * O aluno tenta realizar o pagamento, mas ocorre um erro.
   * Verificar se o sistema exibe uma mensagem de erro apropriada e oferece opções de recuperação.

## Planeamento da Sprint

<table border="1">
 <tr> 
    <th>UC</th>
    <th>User Story</th>
    <th>Fluxos</th>
    <th>Estimativa</th>
    <th> 6th SB</th>
  </tr>
  <tr>
    <td>C1.01</td>
    <td>3.1a</td>
    <td>FN, A1, A2</td>
    <td> 5d </td>
    <td>  X </td>
  </tr>
 <tr>
    <td>C1.01</td>
    <td>3.1b</td>
    <td> FN</td>
    <td> 3d </td>
    <td>   </td>
  </tr>
  <tr>
    <td>C1.01</td>
    <td>3.1c</td>
    <td> FN</td>
    <td> 2d </td>
    <td>   </td>
  </tr>
  <tr>
    <td>C1.01</td>
    <td>3.1d</td>
    <td>FN</td>
    <td> 3d </td>
    <td>   </td>
  </tr>
  <tr>
    <td>C1.09</td>
    <td>4.1a</td>
    <td>FN, B2</td>
    <td> 6d </td>
    <td>  X </td>
  </tr>
  <tr>
    <td>C1.09</td>
    <td>4.1b</td>
    <td>FN</td>
    <td> 2d </td>
    <td>   </td>
  </tr>
  <tr>
    <td>C1.09</td>
    <td>4.1c</td>
    <td>FN</td>
    <td> 3d </td>
    <td>  X </td>
  </tr>
  <tr>
    <td>C1.09</td>
    <td>4.1d</td>
    <td>FN</td>
    <td> 3d </td>
    <td>   </td>
  </tr>
  </table>

  ## Interface Mockups

  ### Mockup para UC1.01
  Consulta detalhes da candidatura
  ![Mockup UC1.01](<Mockup C1.01.png>)

  ### Mockup para UC1.09
  Faz pagamentos mensais
  ![Mockup UC1.09](<Mockup UC1.09.png>)

  ## Diagrama de Sequencia para UC1.01
  Consulta detalhes da candidatura

  ![image](https://github.com/pokepark99/repo_M03/assets/120483565/6db89d1c-94b2-47e6-9306-fb1b601e2f38)


