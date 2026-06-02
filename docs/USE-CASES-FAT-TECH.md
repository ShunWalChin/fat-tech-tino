# 5 casos de uso reais do Tino na FAT Tech

> Como a FAT Tech usa o `fat-tech-tino` no dia a dia da operação. Cada cenário tem um perfil-base sugerido, comandos rodados e o resultado prático.

---

## Caso 1 — Consultor de IA acompanhando o que sai por semana

**Perfil:** consultor estratégico de IA atendendo PMEs. Não pode "perder novidade que muda recomendação ao cliente", mas também não pode passar 2h/dia lendo Twitter.

**Setup:**
```bash
/tino:setup ~/Obsidian/FAT-Tech-Vault
# Edita Tino/_perfil.md adicionando:
#   - "consultoria estratégica de IA"
#   - "verticais: imobiliário, advocacia, clínicas, varejo"
#   - "stack cliente padrão: WhatsApp API + RAG + n8n"
```

**Rotina semanal (segunda 8h):**
```bash
/tino:refresh
```

**Resultado:** 5 cards "foco hoje" alinhados aos verticais. Tudo que é "modelo novo de visão computacional" cai em "ignorar por ora" — não muda nada na vida de cliente B2C de Januária-MG.

**Skill que automatiza:** `tino:refresh` agendado via cron (`0 8 * * 1`).

---

## Caso 2 — Agente de IA conversacional sendo atualizado mensalmente

**Perfil:** desenvolvedora cuidando dos agentes RAG da FAT Tech para 12 clientes ativos. Precisa saber se Claude/GPT/Gemini lançou algo que mude prompt engineering ou custo.

**Setup:**
```bash
/tino:setup ~/Obsidian/FAT-Tech-Vault
# Adiciona em Tino/_perfil.md:
#   - "engenharia de agentes RAG em produção"
#   - "stack: Claude 4.6, OpenAI Realtime, Anthropic SDK Python, Pinecone, n8n"
#   - "foco: redução de custo por conversa, latência <2s, tool use"
```

**Comando ad-hoc:**
```bash
/tino:refresh
# Quando algum item parece grande, favorita no dashboard.html e roda:
/tino:deep-dive 03
```

**Resultado:** Tino entrega 5 novidades semanais filtradas. Quando "Anthropic anuncia caching de prompts" aparece, `/tino:deep-dive` traz tutoriais, calculadora de economia e link pra issue da SDK relevante.

---

## Caso 3 — Marketing tracking de tendências para campanhas

**Perfil:** marketing manager da FAT Tech criando posts educacionais sobre IA. Precisa de tópicos em alta sem entrar em modo "scrolling infinito".

**Setup:**
```bash
/tino:setup ~/Obsidian/FAT-Tech-Vault
# Tino/_perfil.md inclui:
#   - "marketing de conteúdo B2B sobre IA"
#   - "audiência: empresários de PMEs interior do Brasil"
#   - "formatos: carrossel IG, reels, posts LinkedIn"
```

**Integração com `fat-tech-growthOS`:**
```bash
/tino:refresh
# Marca como favorito → vai pra Tino/favoritos/
# No fat-tech-growthOS:
/grow research "$(cat Tino/favoritos/2026-06-anthropic-batch-api.md)"
/grow carousel "como isso muda custos de IA para sua empresa"
```

**Resultado:** loop fechado entre curadoria (Tino) e produção (growthOS).

---

## Caso 4 — Comercial usando para argumentar com cliente

**Perfil:** sales/CS da FAT Tech em reunião com prospect. Cliente pergunta "mas isso de agente de IA não vai ficar obsoleto rápido?". Comercial puxa o Obsidian em 5s.

**Setup:**
```bash
/tino:setup ~/Obsidian/FAT-Tech-Vault
# Perfil minimalista: "vendas consultivas de IA para PMEs"
# E adiciona fontes oficiais (Anthropic, OpenAI, Google AI blogs) na config
```

**Resultado:** o vault tem trail histórico das últimas 12 semanas de novidades em IA, com curadoria pessoal. Em reunião, basta abrir `Tino/novidades/` no Obsidian e mostrar o ritmo de atualização da indústria — argumento de estabilidade técnico-comercial.

---

## Caso 5 — CEO operando sem ler Twitter

**Perfil:** Walfredo (CEO FAT Tech). Não quer redes sociais, mas precisa estar atualizado em IA o suficiente para responder cliente C-level e tomar decisões estratégicas.

**Setup:**
```bash
/tino:setup ~/Obsidian/FAT-Tech-Vault
# Perfil:
#   - "CEO de agência de IA"
#   - "interesse: tendências macro, framework regulatório, big players"
#   - "evitar: hype técnico de baixo nível, micro-otimizações de prompt"
```

**Rotina:**
- Café da manhã (5min): abre `Tino/novidades/` no Obsidian mobile, lê só os cards "foco hoje".
- Sexta (15min): roda `/tino:refresh` no Claude Code, percorre a semana inteira.

**Resultado:** zero Twitter, zero newsletter na caixa. Mantém-se atualizado o suficiente pra contexto estratégico, sem perder tempo com ruído.

---

## Padrão de integração com `fat-tech-growthOS`

A FAT Tech roda os 2 produtos juntos. Conexão típica:

```
Tino (curadoria)
   ↓ favorita item
   ↓ /tino:deep-dive
   ↓ Tino/favoritos/<slug>.md  (contém: o que é, por que importa, link)
   ↓
fat-tech-growthOS (produção)
   ↓ /grow research <slug>      ← reaproveita o deep-dive como base
   ↓ /grow strategy "campanha sobre X"
   ↓ /grow create blog "..."
   ↓ /grow carousel "..."
   ↓
   ↓ Output em growthOS/output/  → publica via /grow publish
```

Esse loop é o que justifica manter os 2 produtos sob o mesmo guarda-chuva FAT Tech: **curadoria alimenta produção**.

---

## Métricas que valem acompanhar

- **Items curados / semana** — tendência de quanto a IA tá soltando coisa
- **% favoritados** — quão alinhado seu perfil está com o que sai
- **Lead time curadoria → conteúdo** — quanto tempo até virar carrossel/post
- **Items ignorados** — confirma se filtro tá brutal o suficiente (target: 60-80% em "ignorar por ora")
