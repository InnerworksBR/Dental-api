# PRD - Agente de IA para Clínica Dentária (WhatsApp)

## Objetivo
Criar um sistema de agendamento automatizado via WhatsApp que permite aos pacientes marcar, reagendar e cancelar consultas sem intervenção humana direta, utilizando IA apenas para a interface de conversação e lógica determinística para a gestão da agenda.

## Requisitos Funcionais

### 1. Fluxo do WhatsApp (Paciente)
- **Saudação e Identificação**: O bot deve identificar se o paciente é novo ou recorrente.
- **Agendamento**: 
    - Buscar horários livres logicamente no banco de dados.
    - **Intervalos de 15 minutos**: As consultas devem ser fragmentadas em blocos de 15 min.
    - **Otimização de Agenda**: Priorizar horários próximos a consultas já existentes para evitar "buracos" na agenda.
    - Oferecer opções de datas/horários próximos.
    - Confirmar dados do paciente e **Plano de Saúde** (se aplicável).
- **Reagendamento**: 
    - Buscar consulta atual.
    - Verificar disponibilidade para a nova data.
    - Atualizar registro (banco e Google Calendar).
- **Cancelamento**:
    - Localizar consulta e marcar como cancelada/disponibilizar o horário no banco e remover do Google Calendar.
- **Transbordo**: Se a IA não entender ou o paciente solicitar, encaminhar para um atendente humano.

### 2. Lógica de Negócio (Backend - Fastify)
- **Agenda Determinística**: Toda a busca por "próximo dia livre" ou "horários disponíveis" deve ser feita via queries SQL/Prisma, sem alucinações da IA.
- **Sincronismo Google Calendar**: Integração bidirecional em tempo real. O que está no banco deve estar no Google e vice-versa.
- **Integração OpenAI**: O ChatGPT será usado apenas para formatar as respostas de forma natural e entender a intenção do usuário.
- **Gestão de Planos**: Cadastro de quais convênios a clínica aceita.
- **Regras de Horário**: Configuração de horários de funcionamento, duração de procedimentos e intervalos.

### 3. Dashboard Administrativo (Frontend - React)
- **Visualização de Agenda**: Calendário/Lista sincronizado com Google Calendar.
- **Gestão de Pacientes**: Cadastro simples e histórico de consultas.
- **Configurações**: Definir horários, planos atendidos e serviços.

## Requisitos Técnicos

- **Backend**: Fastify (Node.js)
- **ORM**: Prisma
- **Banco de Dados**: PostgreSQL
- **IA**: OpenAI API (GPT-4o ou 3.5 Turbo)
- **Frontend**: React + Tailwind CSS
- **Integração WhatsApp**: (A definir: Evolution API, Twilio ou Meta Cloud API)

## Regras de Negócio Específicas
- **Slots**: Consultas sempre múltiplas de 15 minutos.
- **Adjacência**: O sistema deve sugerir horários que colem em agendamentos existentes.
- **Sincronismo**: Google Calendar é a fonte da verdade para eventos externos; o banco é a fonte para dados de pacientes.
- **Planos**: A Dra. deve poder configurar quais planos atende no Dashboard.

## Fases de Desenvolvimento

Para garantir clareza e controle, o desenvolvimento será dividido nas seguintes fases, com commits ao final de cada uma:

### Fase 1: Setup e Infraestrutura
- Configuração do projeto Fastify e React.
- Definição do Schema Prisma (Postgres).
- Configuração de variáveis de ambiente.
- **Commit**: `chore: project setup and database schema`

### Fase 2: Integração Google Calendar
- Autenticação OAuth2.
- Sincronismo inicial (leitura/escrita).
- Webhooks para atualizações.
- **Commit**: `feat: google calendar integration`

### Fase 3: Lógica de Agendamento (O Coração)
- Algoritmo de busca de horários (slots de 15 min).
- Regra de adjacência (evitar buracos).
- Validação determinística de disponibilidade.
- **Commit**: `feat: deterministic scheduling logic`

### Fase 4: Integração OpenAI e Conversação
- Prompts para extração de intenções.
- Formatação de respostas naturais.
- Fluxo de identificação de paciente.
- **Commit**: `feat: openai conversation flow`

### Fase 5: Dashboard Administrativo
- Visualização de calendário.
- Gestão de planos e horários.
- Histórico de pacientes.
- **Commit**: `feat: admin dashboard ui`

### Fase 6: Integração WhatsApp e Webhooks
- Recebimento e envio de mensagens.
- Finalização do webhook principal.
- **Commit**: `feat: whatsapp integration and final webhook`

---

> [!IMPORTANT]
> A IA nunca terá autonomia para "inventar" um horário. Ela sempre receberá uma lista de horários reais vindos do banco de dados para apresentar ao usuário.
