# Plano de Ação: Semana 1 — Validação de Startup de IA

> **Objetivo da semana:** Sair da ideia e chegar em um MVP testável com feedback real de potenciais clientes. Zero enrolação, máxima velocidade.

---

## Dia 1 (Segunda) — Pesquisa de Nicho

**Foco:** Identificar ONDE cavar

**Tarefas:**
- [ ] Listar 5 verticais que te interessam (ex: fiscal, jurídico, saúde, agro, educação)
- [ ] Para cada uma, responder os 7 critérios de seleção (ver `estrategias/startup-ia-2026.md`, seção 6)
- [ ] Pesquisar concorrentes existentes em cada nicho (Google, ProductHunt, Crunchbase)
- [ ] Ranquear os nichos do mais promissor ao menos promissor
- [ ] **Decisão final:** Escolher 1 nicho para seguir

**Entregável:** Lista ranqueada + decisão do nicho escolhido

**Ferramentas:** Google, ChatGPT/Claude para pesquisa, planilha simples

---

## Dia 2 (Terça) — Validação com pessoas reais

**Foco:** Confirmar que a dor é real e que alguém pagaria

**Tarefas:**
- [ ] Identificar 5-10 pessoas que trabalham no nicho escolhido (LinkedIn, contatos, comunidades)
- [ ] Mandar mensagem para pelo menos 5 delas pedindo 15 minutos de conversa
- [ ] Fazer pelo menos 3 conversas de validação
- [ ] Em cada conversa, perguntar:
  - "Qual é o processo mais chato/demorado do seu dia a dia?"
  - "Quanto tempo/dinheiro isso custa?"
  - "Você já tentou resolver isso com alguma ferramenta?"
  - "Se existisse uma solução que fizesse X automaticamente, quanto você pagaria?"
- [ ] Documentar as respostas

**Entregável:** Notas de pelo menos 3 entrevistas com insights claros

**Dica:** NÃO venda nada. Apenas ouça. Você está coletando informação, não fechando negócio.

---

## Dia 3 (Quarta) — Definir proposta de valor e MVP

**Foco:** Cristalizar o que você vai construir

**Tarefas:**
- [ ] Com base nas entrevistas, identificar a dor #1 mais mencionada
- [ ] Escrever uma frase de proposta de valor:
  - Formato: "Nós ajudamos [QUEM] a [FAZER O QUÊ] em [QUANTO TEMPO], sem [DOR ATUAL]"
- [ ] Definir o MVP mínimo absoluto:
  - Qual é a 1 funcionalidade central?
  - O que NÃO vai ter na V1? (listar tudo que pode esperar)
- [ ] Esboçar o fluxo do usuário (pode ser no papel ou Excalidraw)
- [ ] Definir stack técnico (usar a recomendação do doc de estratégia)

**Entregável:** One-pager do produto com proposta de valor + escopo do MVP

---

## Dia 4 (Quinta) — Prototipar o MVP

**Foco:** Construir a versão mais simples que funciona

**Tarefas:**
- [ ] Configurar o projeto (repositório, ambiente, API keys)
- [ ] Implementar a funcionalidade central usando API do Claude ou GPT
- [ ] Foco total em: input do usuário → processamento com IA → output útil
- [ ] NÃO se preocupar com: design bonito, autenticação, deploy, escalabilidade
- [ ] Testar com dados reais do nicho (se possível)

**Entregável:** Protótipo funcional rodando localmente

**Stack sugerido para velocidade máxima:**
```
Frontend: Streamlit (Python) ou Next.js (se quiser algo mais polido)
Backend:  Python + Claude API
Banco:    SQLite (sim, SQLite — é um MVP)
```

---

## Dia 5 (Sexta) — Polir MVP + Landing Page

**Foco:** Tornar o MVP apresentável e criar presença online mínima

**Tarefas:**
- [ ] Resolver os bugs mais críticos do protótipo
- [ ] Adicionar 2-3 melhorias baseadas no que você percebeu ontem
- [ ] Criar uma landing page simples (1 página):
  - Headline com proposta de valor
  - 3 bullets de benefícios
  - Screenshot/GIF do produto
  - Botão de "Quero testar" / "Agendar demo"
- [ ] Deploy do MVP (Vercel, Railway, ou Streamlit Cloud)
- [ ] Deploy da landing page

**Entregável:** MVP acessível online + landing page publicada

**Ferramentas para landing page rápida:** Carrd.co, Vercel + Next.js template, ou até Notion com domínio customizado

---

## Dia 6 (Sábado) — Feedback real

**Foco:** Colocar o MVP na frente de pessoas reais

**Tarefas:**
- [ ] Enviar o link do MVP para as 3+ pessoas que você entrevistou no Dia 2
- [ ] Pedir que usem e deem feedback honesto
- [ ] Observar (se possível, fazer chamada enquanto eles usam — ver onde travam)
- [ ] Postar em comunidades relevantes (Reddit, grupos de WhatsApp/Telegram do nicho, Twitter/X)
- [ ] Documentar todo feedback recebido
- [ ] Categorizar: bugs | features pedidas | elogios | objeções

**Entregável:** Documento de feedback organizado por categoria

**Pergunta-chave para cada testador:** "Você pagaria R$ X/mês por isso? Se não, o que falta?"

---

## Dia 7 (Domingo) — Revisão e próximos passos

**Foco:** Refletir, ajustar e planejar a Semana 2

**Tarefas:**
- [ ] Revisar todo o feedback do Dia 6
- [ ] Responder honestamente:
  - A dor é real o suficiente para as pessoas pagarem?
  - O MVP resolve o problema de forma convincente?
  - Existe mercado grande o suficiente?
- [ ] Tomar uma decisão:
  - **Continuar:** Seguir com este nicho e produto → planejar Semana 2
  - **Pivotar:** Mudar o produto ou a abordagem dentro do mesmo nicho
  - **Abandonar:** Escolher outro nicho e repetir a Semana 1
- [ ] Se continuar, rascunhar o plano da Semana 2:
  - Foco em: primeiros clientes pagantes, melhorias no produto, precificação
- [ ] Atualizar o documento de estratégia com aprendizados

**Entregável:** Decisão tomada + plano da Semana 2 rascunhado

---

## Métricas de sucesso da Semana 1

| Métrica | Meta mínima |
|---------|------------|
| Entrevistas de validação realizadas | 3+ |
| Nicho escolhido com convicção | Sim |
| MVP funcional construído | Sim |
| Pessoas que testaram o MVP | 3+ |
| Alguém disse que pagaria | 1+ |
| Landing page no ar | Sim |

## Mentalidade da semana

> **"Done is better than perfect."**
> O objetivo NÃO é construir um produto perfeito. É validar se existe um negócio real.
> Se no final da semana você tem 1 pessoa disposta a pagar, você tem um negócio.
> Se ninguém quer pagar, você economizou meses de trabalho jogado fora.

---

*Nota criada em: Março 2026*
*Referência: `estrategias/startup-ia-2026.md`*
