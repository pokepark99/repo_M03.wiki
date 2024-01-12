# Definição do Negócio  


## Modelagem dos Processos de Negócios e suas Definições

![Alt text](image-17.png)
Neste primeiro diagrama o processo inicia-se com o pedido de candidatura do aluno, onde passará para a verficação dos respetivos dados da candidatura. Quando o rececionista acaba de verificar os dados, ele ou aceita os dados, caso esteja tudo correto com eles, ou nao aceita caso haja algum erro.Caso haja algum erro, o pedido é negado e o aluno tem a opção de modificá-lo ou não, caso queira ele altera os dados e ele é enviado de novo para a verificação dos dados. Se ele aceitar os dados, passa para a verificação disponibilidade dos quartos. Se estiver tudo confirmado(ou seja, dados e quartos disponiveis confirmados) o rececionista regista o aluno, arquiva o processo de candidatura e o aluno recebe uma notificação que o seu pedido foi aceite.Caso ele nao confirme(houve algum problema com a associação aos quartos) ele indica o motivo e termina o processo.

![Alt text](image-12.png)

No segundo diagrama, o aluno inicia o processo ao fazer um pedido na limpeza/lavandaria. Em seguida, a funcionária avalia o pedido do aluno. Se o pedido não for aceite, o funcionário fornece um motivo para a recusa. O aluno recebe a justificativa da recusa. Se a funcionária aceitar, o pedido do aluno, o serviço de limpeza e lavagem é realizado.

![Alt text](image-9.png)

No terceiro diagrama, o aluno faz um registro para efectuar uma reserva. A rececionista é responsável por armazenar os registros das marcações.


## Modelo de Dominio

Este modelo auxilia as partes interessadas a ter uma melhor perceção do domínio do sistema.
Para isso usamos um diagrama de classes UML para capturar as entidades de negócios deste projeto.


### Diagrama
Diagrama UML que representa as entidades do negócio.

 ![Diagrama UML](<Diagrama UML_2-1.png>)

### Definições

* **Aluno:** Representa o aluno que vai alugar um quarto na residência.
* **Candidatura de estadia:** O pedido que indica quando e por quanto tempo o aluno quer alugar um quarto na residência. Este pedido precisa de ser aprovado.
* **Check-in:** Feito depois de um pedido de estadia ser aprovado. Feito pelo aluno antes do primeiro dia da estadia.
* **Check-out:** Feito pelo aluno quando ele quiser acabar com a estadia. Pode ser feito antes da data final da estadia.
* **Quarto:** Indica o quarto reservado do aluno. Cada aluno só pode reservar um quarto de cada vez. 
* **Pedido de Limpeza ou Lavandaria:** Um pedido feito pelos alunos para lavandaria ou limpeza do seu quarto. Este pedido precisa de ser aprovado.
* **Serviço de Limpeza:** Indica o estado do pedido de limpeza. 
* **Funcionário:** Indica o funcionário de limpeza relacionado a um serviço. Cada funcionário pode ser responsável por mais do que um serviço.






