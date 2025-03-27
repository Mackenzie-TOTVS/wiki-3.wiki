# TG3 - Levantamento e especificação de requisitos

---

## Levantamento de requisitos:

### Utilize os artefatos produzidos até agora para realizar o levantamento dos principais requisitos do sistema proposto

Com base nos artefatos já produzidos (modelo de casos de uso, descrição do sistema, visão geral e modelagem de domínio), foram levantados os seguintes **requisitos funcionais** e **requisitos não funcionais** do sistema **AgendeJá – Sistema de Agendamento de Consultas Médicas**.

---

### Vocês podem realizar uma coleta colaborativa entre os componentes do grupo. Experimentem fazer uma rodada sozinhos, levem seus requisitos para a reunião e definam os requisitos de forma colaborativa.

Cada integrante do grupo realizou individualmente o levantamento de requisitos a partir dos artefatos desenvolvidos. Em uma reunião colaborativa, os itens foram discutidos, consolidados e priorizados com base na importância e viabilidade de implementação no sistema.

---

## Especificação de requisitos:

### Os requisitos do sistema devem ser formalizados em uma especificação de requisitos

A seguir, os requisitos foram organizados e formalizados conforme as categorias estabelecidas: **funcionais**, **não funcionais** e **regras de negócio**.

---

### O template dos requisitos suplementares deve ser utilizado para construir a especificação

Utilizou-se como base o template de especificação suplementar, abordando requisitos não funcionais agrupados por categorias como desempenho, usabilidade, segurança e confiabilidade.

---

### Crie uma seção para descrever os requisitos funcionais. Esses requisitos podem ser descritos utilizando casos de uso.

#### Requisitos Funcionais (RF)

| ID   | Descrição                                                                 | Prioridade |
|------|---------------------------------------------------------------------------|------------|
| RF01 | O paciente pode se cadastrar no sistema.                                  | Alta       |
| RF02 | O paciente pode realizar login com CPF e senha.                           | Alta       |
| RF03 | O paciente pode agendar uma consulta selecionando especialidade, data e horário disponíveis. | Alta |
| RF04 | O sistema exibe os horários disponíveis para cada médico.                 | Alta       |
| RF05 | O médico pode visualizar e gerenciar sua agenda.                          | Alta       |
| RF06 | O paciente pode receber notificações de lembrete da consulta por e-mail.  | Média      |
| RF07 | A recepcionista pode visualizar todos os agendamentos do dia.             | Média      |
| RF08 | O paciente pode cancelar ou reagendar a consulta.                         | Média      |
| RF09 | O sistema permite que o administrador cadastre médicos e especialidades.  | Baixa      |

#### Caso de Uso Exemplo – Agendar Consulta

1. O paciente acessa o sistema e faz login.
2. Seleciona a opção "Agendar Consulta".
3. Escolhe a especialidade médica.
4. O sistema exibe os médicos disponíveis e seus horários.
5. O paciente escolhe uma data e horário e confirma.
6. O sistema agenda a consulta e envia notificação por e-mail.

---

### Crie seções para descrever os requisitos não funcionais

#### Requisitos Não Funcionais (RNF)

| ID   | Categoria     | Descrição                                                                 | Prioridade |
|------|---------------|---------------------------------------------------------------------------|------------|
| RNF01| Desempenho    | O sistema deve carregar páginas em no máximo 2 segundos.                  | Alta       |
| RNF02| Usabilidade   | A interface deve ser simples e intuitiva para todos os perfis de usuário. | Alta       |
| RNF03| Segurança     | O sistema deve seguir a LGPD para proteção de dados dos pacientes.        | Alta       |
| RNF04| Confiabilidade| O sistema deve garantir 99% de disponibilidade mensal.                    | Alta       |
| RNF05| Manutenibilidade | O código do sistema deve estar documentado para facilitar futuras alterações. | Média |
| RNF06| Interface     | O sistema deve ser acessível em navegadores modernos (Chrome, Firefox).   | Média      |

---

### Crie uma seção para descrever regras de negócio

#### Regras de Negócio

| ID   | Regra                                                                                      | Mutabilidade | Fonte               |
|------|---------------------------------------------------------------------------------------------|--------------|---------------------|
| RN01 | Um paciente pode ter no máximo 3 agendamentos ativos por vez.                              | Média        | Política da clínica |
| RN02 | Agendamentos devem ser feitos com no mínimo 24h de antecedência.                           | Alta         | Fluxo de atendimento|
| RN03 | Consultas não confirmadas 2h antes do horário serão canceladas automaticamente.             | Alta         | Política de agendamento |
| RN04 | Apenas administradores podem cadastrar médicos no sistema.                                 | Baixa        | Regra interna       |
| RN05 | Médicos não podem agendar consultas em horários sobrepostos.                               | Alta         | Regras do sistema   |

---

> ✅ **Observação:** Todos os itens acima foram organizados para serem publicados em uma única página da Wiki do projeto, conforme solicitado.

