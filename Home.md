# TG3 - Levantamento e especificação de requisitos

---

## Levantamento de requisitos:

###  "Utilize os artefatos produzidos até agora para realizar o levantamento dos principais requisitos do sistema proposto"
#1. Introdução ao Levantamento de Requisitos
Com base nos artefatos já desenvolvidos (como modelagem de domínio, descrição do sistema e casos de uso), é possível extrair os principais requisitos funcionais e não funcionais do sistema AgendeJá, uma plataforma voltada ao agendamento de consultas médicas.

## 2. Requisitos Funcionais (RF)

Estes são os comportamentos e funcionalidades que o sistema deve possuir:

| Código | Descrição do Requisito Funcional |
|--------|----------------------------------|
| RF01   | O sistema deve permitir o **cadastro de pacientes** com dados pessoais e login. |
| RF02   | O sistema deve permitir o **cadastro de médicos**, suas especialidades e horários disponíveis. |
| RF03   | O paciente deve ser capaz de **agendar uma consulta médica online**. |
| RF04   | O sistema deve disponibilizar **uma agenda com horários livres** conforme a especialidade médica. |
| RF05   | O médico deve poder **visualizar sua agenda de consultas**. |
| RF06   | O paciente deve poder **cancelar ou reagendar consultas**. |
| RF07   | O sistema deve enviar **notificações automáticas** aos usuários sobre agendamentos, cancelamentos e lembretes. |
| RF08   | O sistema deve permitir **login com autenticação** para médicos e pacientes. |
| RF09   | O administrador deve poder **gerenciar usuários e consultas**. |



## 3. Requisitos Não Funcionais (RNF)

Estes são critérios de qualidade, restrições técnicas e operacionais do sistema:

| Código | Descrição do Requisito Não Funcional |
|--------|--------------------------------------|
| RNF01  | O sistema deve possuir uma **interface intuitiva e responsiva**. |
| RNF02  | O sistema deve garantir **segurança e proteção de dados pessoais**, conforme a LGPD. |
| RNF03  | O sistema deve ser acessível via **navegadores web em múltiplos dispositivos** (desktop e mobile). |
| RNF04  | O tempo de resposta para agendamento deve ser **inferior a 2 segundos**. |
| RNF05  | A base de dados deve estar disponível **24h por dia, 7 dias por semana**. |
| RNF06  | As notificações devem ser enviadas **via e-mail e/ou SMS**, conforme configuração do usuário. |


## 4. Regras de Negócio

| Código | Regra de Negócio                                                                 | Mutabilidade | Fonte              |
|--------|-----------------------------------------------------------------------------------|--------------|--------------------|
| RN01   | Um paciente só pode agendar no máximo 3 consultas por semana.                    | Média        | Política interna   |
| RN02   | Um médico não pode ter dois agendamentos no mesmo horário.                       | Baixa        | Regras do sistema  |
| RN03   | Consultas devem ser marcadas com pelo menos 24 horas de antecedência.            | Alta         | Processo da clínica|
| RN04   | Se o paciente não confirmar até 1 hora antes, a consulta é automaticamente cancelada. | Alta     | Fluxo operacional  |


---
## Coleta colaborativa de requisitos

Cada membro do grupo fez uma rodada individual de levantamento de requisitos. Durante a reunião, as ideias foram discutidas e consolidadas em uma lista única de funcionalidades prioritárias do sistema AgendeJá.

#### Exemplo de requisitos trazidos individualmente:
- Paciente pode marcar consulta 
- Médico pode ver sua agenda 
- Recepcionista pode alterar horários 

#### Resultado da reunião:
Requisitos consolidados e aprovados pelo grupo:
1. Paciente pode agendar, remarcar ou cancelar consultas.
2. Médico pode visualizar e organizar sua agenda.
3. O sistema envia lembretes automáticos para o paciente.
4. A recepcionista pode verificar e editar os horários do dia.

