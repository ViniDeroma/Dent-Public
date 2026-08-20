# Smiyle — Plataforma SaaS de Atendimento Odontológico via WhatsApp

Sistema completo para clínicas odontológicas: bot de IA com agendamento inteligente, painel de gestão, automações, relatórios financeiros e conformidade LGPD — tudo via WhatsApp.

---

## O que é o Smiyle

O Smiyle é um SaaS multi-tenant onde cada clínica odontológica tem seu próprio número de WhatsApp, bot de IA personalizado e painel de gestão completo. O bot responde pacientes 24h, agenda consultas, envia lembretes e transcreve áudios — tudo sem intervenção humana.

```
Paciente → WhatsApp → Bot de IA → Agendamento confirmado
                                 ↓
                         Painel da Clínica
                    (equipe acompanha em tempo real)
```

---

## Funcionalidades

### Bot de IA (WhatsApp)

| Capacidade | Detalhe |
|---|---|
| Agendamento completo | Coleta nome, procedimento, dentista e data via conversa natural |
| Sugestão de horários | Propõe próximos horários reais disponíveis na agenda |
| Multi-dentista | Atribui dentista por disponibilidade; sem revelar nomes desnecessariamente |
| Convênios | Responde quais procedimentos aceitam qual convênio, por dentista |
| Confirmação interativa | Paciente confirma ou cancela pelo próprio WhatsApp |
| Proposta de horário | Dentista propõe → bot notifica paciente → paciente confirma ou rejeita |
| Reagendamento e cancelamento | Paciente solicita; bot renegocia e atualiza agenda |
| Dúvidas gerais | Responde sobre procedimentos, valores e convênios |
| Lembrete 24h antes | Paciente confirma, reagenda ou cancela diretamente pelo WhatsApp |
| Follow-up pós-consulta 48h | Solicita avaliação no Google Maps |
| Lembrete de retorno 6 meses | Aviso automático para retorno semestral |
| Lista de espera | Notifica automaticamente quando surge vaga |
| Transcrição de áudio | Mensagens de voz transcritas antes de processar |
| Período de férias | Responde com mensagem de recesso quando configurado |
| Notificação ao dentista | WhatsApp em novos agendamentos e transferências |
| Notas de paciente | Salva observações persistentes entre conversas |
| Transferência para humano | Encaminha ao atendente com histórico completo |
| Comportamento de vendas | Responde a hesitações, objeções de preço e comparações com concorrência |

### Painel Web

#### Dashboard
- KPIs do mês: conversas, pacientes, agendamentos, taxa via bot
- Gráfico de agendamentos por dia, semana ou mês
- Lembretes do dia: enviados, confirmados, reagendados, sem resposta
- Lista de agendamentos do dia com status em tempo real
- Status da conexão WhatsApp, plano atual e receita estimada

#### Agendamentos
- Calendário visual (mês / semana / dia) e modo lista
- Criar, editar, cancelar agendamentos manualmente
- Filtros por dentista, status e busca por nome/telefone
- **Fluxo de proposta de horário**: dentista propõe → bot envia ao paciente → paciente responde
- Agendamentos aguardando proposta de horário destacados no Dashboard
- Exportar para Google Agenda (compatível Android e iOS)
- Exclusão em lote

#### Conversas (WhatsApp)
- Histórico completo de cada conversa
- Envio manual de mensagem pelo atendente
- Respostas rápidas (templates pré-configurados)
- Transferir para atendimento humano / devolver ao bot
- Encerrar / reabrir conversa
- Exportar conversa para Excel

#### Pacientes
- Cadastro com histórico de agendamentos e conversas
- Criação automática no primeiro contato via WhatsApp
- Exportar dados individuais (conformidade LGPD)
- Bloquear / desbloquear paciente

#### Relatórios Financeiros
- Receita total com breakdown por método de pagamento (Pix, Cartão, Dinheiro, Convênio)
- Despesas operacionais (manuais e recorrentes automáticas)
- Parcelamentos: controle de pagamentos em múltiplas parcelas
- Orçamentos: envio via bot, aceite/rejeição, geração de agendamento automático
- **Estoque de Materiais**: cadastro de insumos, vínculos procedimento→material, dedução automática de estoque ao concluir consulta
- Comissões por dentista
- Lucro líquido = Receita − Despesas − Comissões − Custo de materiais
- Exportação Excel e relatório PDF mensal (enviado via WhatsApp no dia 1)

#### Outras páginas
- **Lista de Espera** — pacientes aguardando vaga, notificados automaticamente
- **Anotações** — notas da equipe e do bot, vinculadas a pacientes
- **Respostas Rápidas** — templates reutilizáveis para atendentes
- **Eficiência do Bot** — métricas de agendamentos via bot vs. manual
- **Simulador do Bot** — testa o bot com o mesmo engine de produção
- **Monitor WhatsApp** — status da conexão em tempo real, QR Code
- **Backup** — Excel da clínica (manual ou automático) + SQL completo (diário, automático)
- **Google Agenda** — sincronização OAuth2 com Google Calendar
- **Notificações** — agenda do dia, lembretes pendentes, badge de novos eventos
- **Cobrança** — assinatura Stripe, histórico de pagamentos, portal do cliente

---

## Provedores WhatsApp

Cada clínica usa exatamente um provedor, configurável pelo painel:

| | Evolution API | Z-API | Meta API Oficial |
|---|:---:|:---:|:---:|
| **Tipo** | WhatsApp Web (não oficial) | WhatsApp Web (não oficial) | API Oficial Meta |
| **Risco de ban** | Sim | Sim | Não |
| **Reconexão automática** | Sim | Não (manual) | Sempre conectada |
| **Transcrição de áudio** | Limitada | Sim | Sim |
| **Lembrete 24h** | ✓ | ✓ | ✓ |
| **Pós-consulta 48h** | — | — | ✓ |
| **Retorno semestral** | — | — | ✓ |
| **Follow-up automático** | — | ✓ | ✓ |
| **Mensagem de aniversário** | — | ✓ | ✓ |

---

## Planos

| Plano | Provedor WhatsApp | Recursos incluídos |
|---|---|---|
| **Evolution API** | Evolution API (self-hosted) | Bot + agendamento + painel básico |
| **Z-API** | Z-API | Tudo do anterior + anotações, eficiência do bot, follow-up, aniversário |
| **Meta API** | Meta Oficial | Tudo + financeiro completo, estoque, orçamentos, parcelamentos, relatório mensal |

Cada plano suporta seats adicionais (dentistas/atendentes extras).

---

## Roles

| Role | Acesso |
|---|---|
| **Dono (owner)** | Acesso completo à sua clínica |
| **Atendente** | Operacional: agendamentos, conversas, pacientes. Sem acesso a financeiro ou configurações |

---

## Automações Agendadas

| Automação | Frequência |
|---|---|
| Lembrete de consulta 24h antes | A cada hora |
| Follow-up pós-consulta (48h) | A cada hora |
| Lembrete de retorno semestral | Diária |
| Follow-up de conversas paradas | A cada 30 min |
| Mensagem de aniversário | Diária |
| Relatório PDF mensal | Dia 1 de cada mês |
| Backup automático | Configurável |
| Despesas recorrentes | Dia 1 de cada mês |
| Envio de proposta de horário | A cada 2 min |
| Sincronização Google Agenda | A cada 30 seg |

---

## Segurança e LGPD

- Dados de pacientes (nome, telefone, notas) **criptografados em repouso** no banco de dados
- Autenticação com JWT em cookie HTTPOnly — token nunca exposto ao JavaScript
- 2FA por email disponível para todos os usuários
- Reset de senha seguro (token de uso único, expira em 2h)
- Exportação completa dos dados de cada paciente (direito de portabilidade LGPD)
- Exclusão em cascata: remover paciente apaga todos os dados associados (direito ao esquecimento)
- Campo de consentimento LGPD por paciente

---

## Stack Tecnológica

| Camada | Tecnologia |
|---|---|
| Backend | Python · FastAPI · PostgreSQL · Redis · Celery |
| Frontend | React · Vite · Tailwind CSS |
| IA | Claude Sonnet (Anthropic) · Whisper (transcrição) |
| Infraestrutura | Docker · Nginx · Cloudflare R2 |
| Pagamentos | Stripe |
