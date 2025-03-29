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

Esta seção descreve os **requisitos funcionais** do sistema AgendeJá sob a forma de **casos de uso**, permitindo visualizar de maneira mais clara as interações entre os usuários (atores) e o sistema. Cada requisito funcional já identificado foi convertido em um cenário prático, com início, ações do usuário e respostas do sistema.


### Caso de Uso 01 – Cadastrar Paciente

**Ator:** Paciente  
**Descrição:** O paciente acessa o sistema e realiza seu cadastro informando dados pessoais e criando login e senha.  
**Fluxo Principal:**
1. O paciente acessa a tela de cadastro.
2. Informa nome, e-mail, CPF, data de nascimento e cria uma senha.
3. O sistema valida os dados e armazena o cadastro.
4. Mensagem de sucesso é exibida.



### Caso de Uso 02 – Cadastrar Médico

**Ator:** Administrador  
**Descrição:** O administrador registra um novo médico, sua especialidade e agenda de horários.  
**Fluxo Principal:**
1. O administrador acessa a área de administração.
2. Clica em "Cadastrar novo médico".
3. Preenche nome, CRM, especialidade e horários disponíveis.
4. O sistema salva os dados e exibe mensagem de sucesso.


### Caso de Uso 03 – Agendar Consulta

**Ator:** Paciente  
**Descrição:** O paciente escolhe uma especialidade e horário disponível para agendar uma consulta.  
**Fluxo Principal:**
1. O paciente realiza login e acessa a área de agendamento.
2. Escolhe a especialidade médica desejada.
3. Visualiza os médicos e horários disponíveis.
4. Seleciona um horário e confirma o agendamento.
5. O sistema registra a consulta e envia uma notificação de confirmação.



### Caso de Uso 04 – Visualizar Agenda

**Ator:** Médico  
**Descrição:** O médico acessa sua conta para consultar sua agenda de atendimentos.  
**Fluxo Principal:**
1. O médico realiza login.
2. Acessa o menu "Minha agenda".
3. Visualiza a lista de pacientes e horários marcados.



### Caso de Uso 05 – Cancelar ou Remarcar Consulta

**Ator:** Paciente  
**Descrição:** O paciente acessa suas consultas agendadas e opta por cancelar ou reagendar.  
**Fluxo Principal:**
1. O paciente acessa a área "Minhas consultas".
2. Escolhe a consulta que deseja modificar.
3. Clica em "Cancelar" ou "Reagendar".
4. O sistema atualiza o status da consulta e envia notificação.


### Caso de Uso 06 – Enviar Notificações

**Ator:** Sistema (automático)  
**Descrição:** O sistema envia mensagens automáticas para lembrar, confirmar ou notificar alterações nas consultas.  
**Fluxo Principal:**
1. Uma nova consulta é criada, cancelada ou alterada.
2. O sistema identifica a ação e agenda o envio de notificação.
3. O paciente e/ou médico recebem o aviso via e-mail/SMS.



### Caso de Uso 07 – Login com Autenticação

**Atores:** Paciente, Médico, Administrador  
**Descrição:** O usuário acessa sua conta no sistema com login e senha.  
**Fluxo Principal:**
1. O usuário acessa a tela de login.
2. Informa CPF e senha.
3. O sistema valida os dados e permite o acesso ao painel correspondente ao tipo de usuário.



### Caso de Uso 08 – Gerenciar Usuários e Consultas

**Ator:** Administrador  
**Descrição:** O administrador pode editar, excluir ou cadastrar novos usuários e visualizar o histórico de consultas.  
**Fluxo Principal:**
1. O administrador acessa a área de gerenciamento.
2. Escolhe entre "Usuários" ou "Consultas".
3. Executa ações como editar cadastro, remover consulta ou visualizar relatórios.



![image](https://github.com/user-attachments/assets/3375d8ac-04c9-469e-9d99-0cd372aafb99)

---

## 6. Requisitos Não Funcionais – Descrição Detalhada

Nesta seção, descrevemos os **Requisitos Não Funcionais (RNFs)** do sistema AgendeJá.  
Esses requisitos não envolvem ações diretas dos usuários, mas definem **características importantes de qualidade**, como desempenho, segurança, usabilidade, confiabilidade e disponibilidade do sistema.



### RNF01 – Interface Intuitiva e Responsiva

**Objetivo:**  
Garantir uma experiência fácil e agradável para todos os usuários, independentemente do dispositivo utilizado.

**Descrição:**  
O sistema AgendeJá deve ter uma interface amigável e de fácil navegação. Todos os botões, formulários e telas devem estar bem organizados, com foco na usabilidade. A interface deve se ajustar automaticamente a diferentes tamanhos de tela (computadores, tablets, celulares), mantendo a legibilidade e acessibilidade.

**Impacto no sistema:**  
Melhora a experiência do usuário, reduz a taxa de erro e aumenta a adesão ao sistema.



### RNF02 – Segurança e Proteção de Dados

**Objetivo:**  
Proteger os dados pessoais dos pacientes, médicos e demais usuários do sistema.

**Descrição:**  
O sistema deve seguir as diretrizes da LGPD (Lei Geral de Proteção de Dados), garantindo que todas as informações armazenadas — como CPF, histórico de consultas e dados cadastrais — estejam criptografadas e acessíveis apenas a usuários autorizados.

**Impacto no sistema:**  
Evita vazamentos de dados, garante conformidade legal e aumenta a confiança dos usuários.



### RNF03 – Compatibilidade com Dispositivos e Navegadores

**Objetivo:**  
Permitir que o sistema funcione corretamente em diferentes plataformas e navegadores.

**Descrição:**  
O AgendeJá deve ser compatível com os principais navegadores modernos (Google Chrome, Firefox, Safari) e dispositivos (smartphones, tablets e desktops). O layout e as funcionalidades devem permanecer operacionais em qualquer cenário de uso.

**Impacto no sistema:**  
Amplia o acesso ao sistema, reduz limitações técnicas e melhora a inclusão digital.


### RNF04 – Tempo de Resposta

**Objetivo:**  
Oferecer agilidade no uso do sistema e nas principais interações com o usuário.

**Descrição:**  
A página de agendamento e outras operações críticas devem ser carregadas em no máximo **2 segundos** em 90% dos acessos. Essa resposta rápida melhora a percepção de qualidade e evita frustrações no uso.

**Impacto no sistema:**  
Melhora o desempenho percebido e evita abandono do sistema por lentidão.



### RNF05 – Alta Disponibilidade

**Objetivo:**  
Manter o sistema acessível a qualquer momento, inclusive fora do horário comercial.

**Descrição:**  
O sistema deve estar no ar 24 horas por dia, 7 dias por semana, sem interrupções inesperadas. Em caso de manutenção programada, os usuários devem ser notificados com antecedência mínima de 24 horas.

**Impacto no sistema:**  
Garante continuidade do serviço, permite agendamento em horários flexíveis e reduz falhas operacionais.



### RNF06 – Envio de Notificações

**Objetivo:**  
Manter pacientes e médicos informados sobre suas consultas.

**Descrição:**  
O sistema deve enviar automaticamente notificações por e-mail e/ou SMS para lembrar, confirmar ou alertar sobre agendamentos, cancelamentos e alterações. O canal de envio será definido pelo usuário no momento do cadastro.

**Impacto no sistema:**  
Reduz faltas em consultas, melhora a comunicação e evita conflitos de agenda.



## 7. Regras de Negócio – Descrição Detalhada

Nesta seção são descritas as **Regras de Negócio** que o sistema AgendeJá deve seguir. Essas regras representam as políticas e restrições específicas da clínica que precisam ser respeitadas durante a operação do sistema.

Diferente dos requisitos funcionais, que indicam o que o sistema deve fazer, as regras de negócio representam **limites, critérios ou condições obrigatórias** que devem ser aplicadas a essas funcionalidades.


### RN01 – Limite de agendamentos por paciente

**Regra:**  
Um paciente só pode agendar no máximo 3 consultas por semana.

**Justificativa:**  
Essa regra visa equilibrar a distribuição de horários disponíveis e evitar acúmulo de agendamentos por um único paciente.

**Impacto no sistema:**  
O sistema deve realizar a contagem automática de consultas por paciente a cada semana e bloquear novos agendamentos caso o limite seja atingido.



### RN02 – Prevenção de conflitos de agenda para médicos

**Regra:**  
Um médico não pode ter dois agendamentos no mesmo horário.

**Justificativa:**  
Garante que não haja sobreposição de atendimentos e que o cronograma do médico seja respeitado de forma precisa.

**Impacto no sistema:**  
Antes de confirmar um novo agendamento, o sistema deve verificar se o horário escolhido já está reservado para outro paciente.



### RN03 – Antecedência mínima para agendamento

**Regra:**  
Consultas devem ser marcadas com pelo menos 24 horas de antecedência.

**Justificativa:**  
Garante tempo adequado para organização do atendimento e comunicação com o médico.

**Impacto no sistema:**  
O sistema deve impedir o agendamento de consultas com menos de 24 horas de intervalo entre a data atual e o horário solicitado.



### RN04 – Cancelamento automático por falta de confirmação

**Regra:**  
Se o paciente não confirmar até 1 hora antes, a consulta é automaticamente cancelada.

**Justificativa:**  
Evita ocupação de horários com pacientes que não comparecerão, abrindo a agenda para outras marcações.

**Impacto no sistema:**  
O sistema deve verificar o status de confirmação de cada consulta e executar o cancelamento automático quando a regra for violada, além de notificar os envolvidos.



## Considerações finais

As regras descritas acima são essenciais para garantir o bom funcionamento do sistema AgendeJá dentro da realidade operacional da clínica.  
Elas devem ser implementadas de forma **automática e validada pelo sistema**, garantindo que nenhum usuário burle os critérios definidos.

Essas regras também se relacionam diretamente com os requisitos funcionais já definidos, garantindo **coerência entre o comportamento do sistema e as políticas da instituição.**
