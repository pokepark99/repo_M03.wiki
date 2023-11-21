# Definição dos Requisitos

## Modelos Caso de Uso

### Gestão de Estadias
![Caso de Uso 2](image-25.png)
 * **C1.01 - Consulta detalhes da candidatura:** Consulta detalhes da candidatura de cada aluno. Apenas pode consultar as informações.
 * **C1.02 - Aprova os pedidos de estadias:** Aprova pedidos relacionados às estadias, seja de pedidos de estadia, para qualquer altura ou periodo de tempo, seja de suspensão da estadia.
 * **C1.03 - Emite recibos:** Emite recibos todos os meses referentes aos pagamentos mensais feitos pelos alunos.
 * **C1.04 - Gere check-in e check-out:** Gere check-in do aluno, quando o mesmo chega à residência, e o seu check-out quando este quer se ir embora.
 * **C1.05 - Atualiza disponibilidade dos quartos:** Atualiza a disponibilidade dos quartos quando feito o check.in ou o check-out, atualizando-os para disponíveis ou ocupados consoante a situção.
 * **C1.06 - Consulta detalhes de suas estadias:** Quando vai fazer pedidos de estadia pode consultar as suas estadias anteriores ou futuras, ou até detalhes da atual estadia.
 * **C1.07 - Faz pedidos de estadias:** Faz pedidos para estadia, pode ser feito várias vezes, por periodos de tempo diferentes e em alturas distintas.
 * **C1.08 - Solicita pedido de suspensão da estadia:** Solicita pedido para cancelar a sua estadia, seja a atual ou futuras que tenha feito.
 * **C1.09 - Faz pagamentos mensais:** Paga mensalmente o seu valor associado à sua estadia.
 * **C1.10 - Aceder a detalhes:** Acede aos detalhes referentes aos seus pagamentos, já feitos ou os próximos.
 * **C1.11 - Descarregar recibos:** Descarrega os recbidos após o pagamento. Pode descarregar também recibos referentes a pagamentos antigos.

### Gestão do Ginásio
![Caso de Uso 3](image-24.png)
* **C2.01 - Consulta reservas:** Consulta reservas feitas pelos alunos para utilização do espaço em certo horário.
* **C2.02 - Gerir horários:** Gere os horários para o ginásio. Pode alterar o horário de abertura e fecho do mesmo.
* **C2.03 - Solicita pedidos de manutensão mensais:** Solicita a uma empresa externa manutenção para os equipamentos do ginásio.
* **C2.04 - Consultar horários:** Acede aos horários do ginásio.
* **C2.05 - Reservas do espaço:** Reserva um determinado periodo de tempo para utilização do espaço.
* **C2.06 - Faz check-in e check-out:** Faz check-in e check-out a entrar e a sair do ginásio.


### Gestão da Marcação dos servições de Limpeza e Lavandaria
![Caso de Uso 4](CdUso4.png)
* **C3.01 - Faz Pedido de Limpeza:** O aluno faz um pedido para limpeza do seu quarto.
* **C3.02 - Faz Pedido de Lavandaria:** O aluno faz um pedido para lavandaria do seu quarto.
* **C3.03 - Atualizar Estado dos Pedidos:** Indica se um pedido de limpeza ou lavandaria foi realizado ou não.
* **C3.04 - Consultar Pedidos de Limpeza:** O funcionário de limpeza pode consultar os pedidos de limpeza feitos pelo aluno.
* **C3.05 - Consultar Pedidos de Lavandaria:** O funcionário de limpeza pode consultar os pedidos de lavandaria feitos pelo aluno.

## Regras de Negócio 
As regras de negócio (RN) são dos pontos principais das decisões de negócios. Podem ser alteradas ao longo do tempo e podem ter impacto em mais do que um caso de uso. 
É importante identificá-las e segui-las para um bom funcionamneto do negócio.
* **RN01:** O cancelamneto de reservas de estadia só pode ser efutado até 3 dias antes da data pretendida;
* **RN02:** Os alunos têm até 24h depois da submeter a candidatura para cancelar a mesma;
* **RN03:** As reservas de estadia têm de ser feitas no minimo 3 dias antes da data pretendida;
* **RN04:** O ginásio só suporta no máximo 10 pessoas no mesmo horário;
* **RN05:** As reservas de estadia para estadias curtas (por exemplo, ocupação no verão) têm prioridade para quartos específicos.
* **RN06:** O sistema deve notificar automaticamente os alunos sobre a aprovação ou recusa dos pedidos de estadia. 
    * **Detalhes Técnicos:** 
        * Implementação de um sistema de notificação automatizada que utiliza e-mails, mensagens no aplicativo ou outros meios de comunicação preferenciais dos alunos. 
        * Integração com serviços de envio de e-mails ou notificações push para garantir entregas confiáveis e oportunas.

## Requisitos não funcionais
* **RNF01:** Os alunos irão necessitar de fazer login com a sua conta da escola para fazer uma candidatura;
    * **Detalhes Técnicos:**
        * A autenticação será realizada por meio de login único (SSO) utilizando as credenciais da conta institucional da escola.
        * Utilização de protocolos seguros, como HTTPS, para garantir a segurança das informações de login.

* **RNF02:** Opera em vários browsers tal como Chrome, Internet Explorer, Firefox e Opera, entre outros;
    * **Detalhes Técnicos:**
        * Compatibilidade com os navegadores mais recentes e amplamente utilizados:
        * Google Chrome (versão 70 ou superior)
        * Mozilla Firefox (versão 63 ou superior)
        * Internet Explorer (versão 11 ou superior)
        * Opera (versão 57 ou superior)
        * Utilização de práticas de desenvolvimento web responsivas para garantir uma experiência consistente em diferentes navegadores.

* **RNF03:** Funciona em dispositivos mobile tal como em PCs;
    * **Detalhes Técnicos:**
        * Design responsivo para garantir a adaptabilidade em diferentes tamanhos de tela, abrangendo dispositivos móveis e PCs.
        * Testes em dispositivos específicos, incluindo smartphones e tablets populares, para garantir a funcionalidade em ambientes móveis.

* **RNF04:** O sistema deve ser compatível com os padrões de acessibilidade para garantir uma experiência inclusiva. 
    
    * **Detalhes técnicos:** garantir que o software seja utilizado de forma eficaz por todas as pessoas, independentemente de suas habilidades físicas, sensoriais ou cognitivas. O sistema deve seguir as diretrizes e normas de acessibilidade, estabelecidas pelo W3C (World Wide Web Consortium), para garantir que pessoas com deficiência tenham igualdade de acesso e uso do software. Isso pode incluir a implementação de recursos como navegação por teclado, descrições de texto para elementos visuais, contraste adequado para pessoas com baixa visão, entre outras práticas que tornam o sistema acessível a todos.

* **RNF05:** O tempo de resposta do sistema para consultas de estadia não deve exceder 3 segundos. 
    * **Detalhes Técnicos:**
        * Implementação de um algoritmo de alocação de quartos que considere a prioridade para estadias curtas.
        * Lógica no sistema que identifica quartos específicos reservados para estadias curtas e os torna prioritários durante o processo de reserva.

## Pressupostos e Restrições
* **PR01:** O processo de candidatura só suporta português e inglês;
* **PR02:** Este projeto estará pronto antes do próximo ano letivo;
* **PR03:** O sistema assume que a infraestrutura de rede na residência universitária é estável e de confiança. 
* **PR04:** O desenvolvimento do projeto deve seguir as práticas éticas e legais de proteção de dados, conforme regulamentações da Comissão Nacional da Proteção de Dados. 