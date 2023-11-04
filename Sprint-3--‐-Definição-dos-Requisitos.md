# Definição dos Requisitos

## Modelos Caso de Uso

### Gestão dos Quartos / Saídas e entradas Use cases (UC1.#)
![Alt text](image-16.png)

Breve descrição dos casos de uso a ser implementados:
 * **Verificar Entradas e saidas dos quartos:** [Descrição]
 * **Gere check-in e check-out:** [Descrição]
 * **Atualiza a disponibilidade dos quartos:** [Descrição]

### Gestão de Estadias
![Alt text](image-18.png)
 * **Consulta detalhes da candidatura:** [Descrição]
 * **Aprova os pedidos de estadias:** [Descrição]
 * **Emite recibos:** [Descrição]
 * **Gere check-in e check-out:** [Descrição]
 * **Atualiza disponibilidade dos quartos:** [Descrição]
 * **Faz pedidos de estadias:** [Descrição]
 * **Solicita pedido de suspensão da estadia:** [Descrição]
 * **Faz pagamentos mensais:** [Descrição]
 * **Aceder a detalhes:** [Descrição]
 * **Descarregar recibos:** [Descrição]

### Gestão do Ginásio
![Alt text](image-19.png)
* **Consulta reservas:** [Descrição]
* **Gerir horários:** [Descrição]
* **Solicita pedidos de manutensão mensais:** [Descrição]
* **Consultar horários:** [Descrição]
* **Reservas do espaço:** [Descrição]
* **Faz check-in e check-out:** [Descrição]


### Gestão da Marcação dos servições de Limpeza e Lavandaria
![Caso de Uso 4](CasoUso4-1.png)

* **Faz Pedido de Limpeza:** O aluno faz um pedido para limpeza do seu quarto.
* **Faz Pedido de Lavandaria:** O aluno faz um pedido para lavandaria do seu quarto.
* **Faz Limpeza/Lavandaria:** O funcionário de limpeza realiza o pedido de limpeza ou lavandaria.
* **Atualizar Estado dos Pedidos:** Indica se um pedido de limpeza ou lavandaria foi realizado ou não.
* **Consultar Pedidos de Limpeza:** O funcionário de limpeza pode consultar os pedidos de limpeza feitos pelo aluno.
* **Consultar Pedidos de Lavandaria:** O funcionário de limpeza pode consultar os pedidos de lavandaria feitos pelo aluno.

## Regras de Negócio 
As regras de negócio (RN) são dos pontos principais das decisões de negócios. Podem ser alteradas ao longo do tempo e podem ter impacto em mais do que um caso de uso. 
É importante identificá-las e segui-las para um bom funcionamneto do negócio.
* **RN01 --:** o cancelamneto de reservas de estadia só pode ser efutado até 3 dias antes da data pretendida;
* **RN02 --:** os alunos têm até 24h depois da submeter a candidatura para cancelar a mesma;
* **RN03 --:** as reservas de estadia têm de ser feitas no minimo 3 dias antes da data pretendida;
* **RN04 --:** 
* **RN05 --:** 

## Requisitos não funcionais
* **RF01:** Os alunos iram necessitar de fazer login com a sua conta da escola para fazer uma candidatura.
* **RF02:** 

## Pressupostos e Restrições
* **PR01:** O processo de candidatura só suporta português e inglês.
* **PR02:** Este projeto estará pronto antes do próximo ano letivo.