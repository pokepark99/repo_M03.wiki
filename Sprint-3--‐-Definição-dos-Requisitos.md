# Definição dos Requisitos

## Modelos Caso de Uso

### Gestão dos Quartos / Saídas e entradas
![Caso de Uso 1](image-26.png)

Breve descrição dos casos de uso a ser implementados:
 * **C1.01 - Controla Entradas e saídas dos quartos:** Controla as entradas e saidas dos alunos nos seus respetivos quartos, têm acesso à hora e dia de cada registo.
 * **C1.02 - Verifica quartos disponíveis:** Consulta/verifica quais quartos disponíveis e dos que estão ocupados quais os respetivos launos associados a eles.

### Gestão de Estadias
![Caso de Uso 2](image-25.png)
 * **C2.01 - Consulta detalhes da candidatura:** Consulta detalhes da candidatura de cada aluno. Apenas pode consultar as informações.
 * **C2.02 - Aprova os pedidos de estadias:** Aprova pedidos relacionados às estadias, seja de pedidos de estadia, para qualquer altura ou periodo de tempo, seja de suspensão da estadia.
 * **C2.03 - Emite recibos:** Emite recibos todos os meses referentes aos pagamentos mensais feitos pelos alunos.
 * **C2.04 - Gere check-in e check-out:** Gere check-in do aluno, quando o mesmo chega à residência, e o seu check-out quando este quer se ir embora.
 * **C2.05 - Atualiza disponibilidade dos quartos:** Atualiza a disponibilidade dos quartos quando feito o check.in ou o check-out, atualizando-os para disponíveis ou ocupados consoante a situção.
 * **C2.06 - Consulta detalhes de suas estadias:** Quando vai fazer pedidos de estadia pode consultar as suas estadias anteriores ou futuras, ou até detalhes da atual estadia.
 * **C2.07 - Faz pedidos de estadias:** Faz pedidos para estadia, pode ser feito várias vezes, por periodos de tempo diferentes e em alturas distintas.
 * **C2.08 - Solicita pedido de suspensão da estadia:** Solicita pedido para cancelar a sua estadia, seja a atual ou futuras que tenha feito.
 * **C2.09 - Faz pagamentos mensais:** Paga mensalmente o seu valor associado à sua estadia.
 * **C2.10 - Aceder a detalhes:** Acede aos detalhes referentes aos seus pagamentos, já feitos ou os próximos.
 * **C2.11 - Descarregar recibos:** Descarrega os recbidos após o pagamento. Pode descarregar também recibos referentes a pagamentos antigos.

### Gestão do Ginásio
![Caso de Uso 3](image-24.png)
* **C3.01 - Consulta reservas:** Consulta reservas feitas pelos alunos para utilização do espaço em certo horário.
* **C3.02 - Gerir horários:** Gere os horários para o ginásio. Pode alterar o horário de abertura e fecho do mesmo.
* **C3.03 - Solicita pedidos de manutensão mensais:** Solicita a uma empresa externa manutenção para os equipamentos do ginásio.
* **C3.04 - Consultar horários:** Acede aos horários do ginásio.
* **C3.05 - Reservas do espaço:** Reserva um determinado periodo de tempo para utilização do espaço.
* **C3.06 - Faz check-in e check-out:** Faz check-in e check-out a entrar e a sair do ginásio.


### Gestão da Marcação dos servições de Limpeza e Lavandaria
![Caso de Uso 4](CdUso4.png)
* **C4.01 - Faz Pedido de Limpeza:** O aluno faz um pedido para limpeza do seu quarto.
* **C4.02 - Faz Pedido de Lavandaria:** O aluno faz um pedido para lavandaria do seu quarto.
* **C4.03 - Atualizar Estado dos Pedidos:** Indica se um pedido de limpeza ou lavandaria foi realizado ou não.
* **C4.04 - Consultar Pedidos de Limpeza:** O funcionário de limpeza pode consultar os pedidos de limpeza feitos pelo aluno.
* **C4.05 - Consultar Pedidos de Lavandaria:** O funcionário de limpeza pode consultar os pedidos de lavandaria feitos pelo aluno.

## Regras de Negócio 
As regras de negócio (RN) são dos pontos principais das decisões de negócios. Podem ser alteradas ao longo do tempo e podem ter impacto em mais do que um caso de uso. 
É importante identificá-las e segui-las para um bom funcionamneto do negócio.
* **RN01:** O cancelamneto de reservas de estadia só pode ser efutado até 3 dias antes da data pretendida;
* **RN02:** Os alunos têm até 24h depois da submeter a candidatura para cancelar a mesma;
* **RN03:** As reservas de estadia têm de ser feitas no minimo 3 dias antes da data pretendida;
* **RN04:** O ginásio só suporta no máximo 10 pessoas no mesmo horário;

## Requisitos não funcionais
* **RF01:** Os alunos iram necessitar de fazer login com a sua conta da escola para fazer uma candidatura;
* **RF02:** Opera em vários browsers tal como Chrome, Internet Explorer, Firefox e Opera, entre outros;
* **RF03:** Funciona em dispositivos mobile tal como em PCs;

## Pressupostos e Restrições
* **PR01:** O processo de candidatura só suporta português e inglês;
* **PR02:** Este projeto estará pronto antes do próximo ano letivo;