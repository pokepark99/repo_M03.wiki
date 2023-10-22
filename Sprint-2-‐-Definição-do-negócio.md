# Definição do Negócio 

Neste primeiro diagrama o processo inicia se com o pedido de candidatura do aluno, onde será colocado numa lista de pedidos pendentes. Quando o rececionista pega no pedido verifica o pedido, vendo se há disponibilidade de quartos para associar ao aluno e vendo de os dados colocados pelo aluno estão atualizados e corretos. Quando concluido os dois, ele aceita ou não o pedido, negando o pedido ele indica o motivo e o aluno recebe a negação do mesmo e o seu respetivo motivo tendo a opção de alterar os dados os terminar por ai, caso o motivo seja algum erro no campo dos dados, ele pode alterá-los e o pedido volta para  alista de pendentes passando pelo mesmo processo. Caso ele aceite, o rececionista associa o aluno a um quarto e arquiva o respetivo processo. O aluno recebe a notificação de aceite e o seu respetivo quarto.

No segundo diagrama, o aluno inicia o processo ao fazer um pedido na limpeza/lavandaira. Em seguida, a funcionária avalia o pedido do aluno; se o pedido não for aceite, o funcionário fornece um motivo para a recusa. O aluno recebe a justificativa da recusa. Se a funcionária aceitar, o pedido do aluno, o serviço de limpeza e lavagem é realizado.

 No terceiro diagrama, o aluno faz um registro para efectuar uma reserva. A rececionista é responsável por armazenar os registros das marcações.



## Modelagem dos Processos de Negócios

![Alt text](image-6.png)
![Alt text](image-5.png)
![Alt text](image-4.png)

## Modelo de Dominio

Este modelo auxilia as partes interessadas a ter uma melhor perceção do domínio do sistema.
Para isso usamos um diagrama de classes UML para capturar as entidades de negócios deste projeto.


### Diagrama
Diagrama UML que representa as entidades do negócio.
 
![Diagrama UML](<Diagrama UML.png>)

### Definições

* **Aluno:** Representa o aluno que vai alugar um quarto na residência.
* **Pedido de reserva de estadia:** O pedido que indica quando e por quanto tempo o aluno quer alugar um quarto na residência. Este pedido precisa de ser aprovado.
* **Aprovado:** Indica o estado do pedido de reserva da estadia, indicado se ele foi aceite ou não.
* **Reserva ginásio:**  Indica a reserva de um tempo no ginásio, feito por um aluno.
* **Check-in:** Feito depois de um pedido de estadia ser aprovado. Feito pelo aluno antes do primeiro dia da estadia.
* **Check-out:** Feito pelo aluno quando ele quisar acabar com a estadia. Pode ser feito antes da data final da estadia.
* **Quarto:** Indica os quartos que podem ser reservados. Cada aluno só pode reservar um quarto de cada vez. 
* **Pedido de Limpeza ou Lavandaria:** Um pedido feito pelos alunos para lavandaria ou limpeza do seu quarto. Este pedido precisa de ser aprovado.
* **Confirmado:** Indica o estado do pedido de limpeza ou lavandaria, indicado se ele foi aceite ou não.






