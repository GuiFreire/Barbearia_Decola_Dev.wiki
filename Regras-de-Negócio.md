Regras de Negócio:

Usuário:
- Usuário tipo 1 = Cliente, tipo 2 = Funcionário;
- Apenas funcionários podem cadastrar outros funcionários;
- Só será disponibilizado um acesso por CPF;
- Só serão aceitos CPFs válidos;
- Nome, CPF, Email, Telefone e Senha não podem ser null;
- Todo funcionário precisa ter uma URL;

Agendamento:
- Agendamento por ser no máximo 2 meses após a data vigente;
- O agendamento só pode ser realizado por usuários cadastrados;
- O mesmo barbeiro não pode realizar 2 agendamentos no mesmo horário;
- Intervalo de horários agendamento de 1 em 1 hora;
- Agendamento só pode ser cancelado até 4 horas antes do horário marcado;
- Um agendamento só pode ter 1 serviço;

Produto:
- Todo produto precisa de um nome, uma descrição e uma URL;

Atendimento:
- Todo atendimento vai para um e-mail pré estabelecido;
- Todos os campos devem ser preenchidos;

Serviço:
- Todo serviço precisa de um nome, descrição e um valor;