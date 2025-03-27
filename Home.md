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


---



# Especificação Suplementar – Sistema AgendeJá

---

## Histórico de Revisões

| Versão | Data       | Descrição                                                      | Autor      |
|--------|------------|----------------------------------------------------------------|------------|
| 1.0    | 27/03/2025 | Primeira versão da especificação suplementar do AgendeJá.      | Bernnardo|

---

## Introdução

Este documento é o repositório de todos os **requisitos não funcionais** do sistema **AgendeJá** não documentados nos casos de uso.

O sistema AgendeJá é uma plataforma web de agendamento de consultas médicas, voltada para facilitar a marcação, gerenciamento e organização das agendas de pacientes, médicos e recepcionistas.

---

## Segurança

- O sistema exige autenticação para todos os perfis de usuários (paciente, médico, recepcionista, administrador).
- A senha do usuário deve conter no mínimo 8 caracteres, incluindo letra maiúscula, minúscula e número.
- Médicos e administradores devem ter autenticação em dois fatores.
- Os dados dos pacientes devem ser protegidos conforme a LGPD.
- Após 5 tentativas de login incorretas, o sistema deve bloquear o acesso por 15 minutos.

---

## Usabilidade

### Fatores Humanos

- O sistema terá uma interface **responsiva**, compatível com computadores, tablets e celulares.
- Todos os botões e textos devem ser legíveis e acessíveis, com contraste adequado de cores.
- Cores que dificultem a visualização para usuários com daltonismo devem ser evitadas.
- Os botões de ação (ex: "Agendar", "Cancelar", "Confirmar") devem ser claramente destacados.
- Alertas importantes (ex: erro no agendamento, confirmação de horário) devem ser emitidos com **feedback visual e sonoro** (vibração ou som no app mobile).
- A navegação entre as páginas deve ser fluida, com menus simples e autoexplicativos.

---

## Confiabilidade

### Facilidade de Recuperação

- Em caso de falha no servidor de envio de notificações (ex: e-mail/SMS), o sistema deve armazenar o evento em log para reenvio posterior automático.
- Caso haja perda de conexão durante o agendamento, o sistema deve manter os dados temporários armazenados no navegador por até 10 minutos.
- Backups da base de dados devem ser realizados diariamente, com retenção de 7 dias.

---

## Desempenho

- O tempo de carregamento da página de agendamento deve ser inferior a **2 segundos** em 90% dos acessos.
- O sistema deve permitir o acesso simultâneo de até **100 usuários ativos** sem impacto perceptível na performance.
- A visualização de agenda do médico deve ocorrer em no máximo 1 segundo após o clique.

---

## 5. Casos de Uso – Requisitos Funcionais

Nesta seção, os requisitos funcionais do sistema AgendeJá são representados visualmente por meio de **casos de uso**, utilizando o padrão UML. O objetivo é ilustrar de forma clara como cada ator interage com o sistema e quais são suas principais funcionalidades.

### Atores identificados:

- **Paciente**: Usuário final que agenda, cancela e recebe notificações sobre consultas.
- **Médico**: Profissional que visualiza sua agenda de atendimentos.
- **Recepcionista**: Pessoa responsável por organizar os horários disponíveis e apoiar o atendimento.
- **Administrador**: Responsável por cadastrar médicos e configurar regras administrativas do sistema.

### Casos de uso representados:

- Cadastrar-se no sistema
- Realizar login
- Agendar consulta
- Cancelar ou remarcar consulta
- Receber notificações automáticas
- Visualizar agenda de consultas
- Gerenciar consultas e horários
- Cadastrar médicos e especialidades

### Diagrama de Casos de Uso:

![image](https://github.com/user-attachments/assets/45e251f5-630d-400d-a84f-233603d8d9a6)



---

Este diagrama auxilia na visualização geral das funcionalidades do sistema e serve como apoio para o desenvolvimento e testes futuros.

