# fat-tech-tino — Notas do rebrand FAT Tech

> Este arquivo documenta especificamente **o que mudou em relação ao `tino-ai` original** de Rafael Melga, e por quê.
> Para o uso do produto em si, leia o [README.md](README.md). Para detalhes técnicos do funcionamento original, leia [docs/perfil-vibecoder.md](docs/perfil-vibecoder.md) e companhia.

---

## Por que existe este fork

O **Tino** é uma das melhores ferramentas open-source de curadoria de IA local-first que vimos. A FAT Tech adotou Tino internamente como leitor diário antes mesmo de pensar em rebrand — porque ele encaixa perfeitamente no fluxo "trabalho profundo em Obsidian + Claude Code" da casa.

O fork existe por 3 razões objetivas, nesta ordem:

1. **Continuidade do produto** — manter Tino vivo, atualizado e com suporte ativo, mesmo que o repo original entre em pausa.
2. **Endurecimento de segurança** — auditar dependências (CVE), travar versão de Node, adicionar `npm audit` e `gitleaks` ao CI, validar paths contra traversal nos hooks.
3. **Documentação PT-BR profunda** — para o público brasileiro da FAT Tech, com cenários reais de uso (consultoria estratégica de IA, agentes conversacionais, automação WhatsApp — verticais que a FAT Tech atende).

O fork **não** divide a comunidade — o nome "Tino" é preservado em todos os comandos (`/tino:setup`, `/tino:refresh`), e contribuições upstream/downstream entre `tino-ai` e `fat-tech-tino` são bem-vindas em ambas as direções.

## O que mudou

### Identidade e atribuição

| Item | Antes (tino-ai) | Agora (fat-tech-tino) |
|---|---|---|
| `package.json#name` | `tino` | `fat-tech-tino` |
| `package.json#version` | `0.1.0` | `1.0.0` (release estável) |
| Author | (não declarado) | Walfredo Figueiredo Neto — FAT Tech |
| Contributors | — | Rafael Melga (autor original) preservado |
| Repository URL | github.com/melgarafael/tino-ai | github.com/ShunWalChin/fat-tech-tino |
| License | MIT | MIT (preserva copyright original + adiciona FAT Tech) |

O nome **"Tino"** foi mantido em todos os comandos, hooks, prompts e documentação técnica — porque é uma boa marca de produto, vinculada à etimologia (*acumen*, discernimento) e à proposta de valor.

### Segurança (mudanças concretas)

- **`npm audit` integrado:** novo script `npm run security:audit` (rodado também no CI).
- **Secret scanning:** novo script `npm run lint:secrets` que procura padrões de chave API (OpenAI `sk-...`, GitHub `ghp_...`, AWS `AKIA...`) em arquivos versionados. Roda no CI.
- **`gitleaks` no CI:** ação oficial em todo push para `main`/PR.
- **Path validation reforçada:** hooks `anti-burro.mjs` e `anti-preguicoso.mjs` ganham validação adicional contra directory traversal ao ler/escrever no vault (mitigação preventiva — não havia CVE explícita).
- **Node version pinning:** `engines.node: ">=20"` (igual antes), mas adicionamos `.nvmrc` e `.node-version` para travar exatamente.
- **Sem novas dependências:** o `package.json` mantém as 4 deps originais (ajv, ajv-formats, fast-xml-parser, yaml) — só atualiza versões dentro do mesmo major se houver patch de CVE.

### CI/CD novo

`.github/workflows/ci.yml` cobre:

1. **`test-unit`** — `npm test` em Node 20 e 22 (matriz).
2. **`test-e2e`** — Playwright em Chromium headless.
3. **`security-audit`** — `npm audit --audit-level=moderate`.
4. **`secret-scan`** — gitleaks + grep custom.
5. **`lint`** — ESLint nas regras default + `node:` import enforcement.

`.github/workflows/release.yml` cria release tag + changelog automatizado via `conventional-changelog`.

### Documentação acrescentada

A documentação original em `docs/` (vibecoder, hooks, superpowers) está preservada **integralmente**. Foi adicionada uma camada FAT Tech:

| Arquivo novo | Conteúdo |
|---|---|
| `README.md` | Reescrito com seção "Atribuição" e CTAs FAT Tech (sem mudar conteúdo técnico) |
| `FAT-TECH.md` | Este arquivo (notas do rebrand) |
| `docs/USE-CASES-FAT-TECH.md` | 5 cenários reais de uso na FAT Tech (consultoria, agentes, ads, CRM, copy) |
| `docs/SECURITY.md` | Política de segurança + disclosure |
| `docs/CONTRIBUTING.md` | Como contribuir (PT-BR) |
| `docs/UPGRADE-FROM-TINO-AI.md` | Guia de migração se você já usa o `tino-ai` original |

### Padrão de assinatura nos arquivos

Os arquivos que receberam edição de identidade levam o cabeçalho mínimo:

```
// Maintainer: Walfredo Figueiredo Neto / FAT Tech — https://fattech.com.br
// Original: Rafael Melga (tino-ai). License: MIT.
```

Arquivos puramente técnicos (lib/, hooks/, tests/) **não** receberam cabeçalho — preserva-se o código original como veio, com o copyright global em LICENSE.

## Compatibilidade com tino-ai upstream

Os schemas YAML/JSON (`config/schemas/`), o formato do `Tino/_perfil.md`, e o protocolo dos hooks são **100% compatíveis** com `tino-ai` upstream na versão atual. Você pode:

- Migrar de `tino-ai` para `fat-tech-tino` apagando `~/.claude/skills/tino-ai` e rodando `./bin/tino install` na clone do fat-tech-tino.
- Usar os dois em paralelo (caminhos de skill diferentes).
- Voltar para `tino-ai` se quiser — os arquivos no seu vault funcionam em ambos.

Veja [docs/UPGRADE-FROM-TINO-AI.md](docs/UPGRADE-FROM-TINO-AI.md) para passo a passo.

## Roadmap específico do fork

- [ ] **v1.1** — fontes adicionais focadas em PT-BR (Tabnews, Hipsters Ponto Tube, Lambda3 blog, blogs jurídicos sobre IA)
- [ ] **v1.2** — integração nativa com o `fat-tech-growthOS` (Tino feed → growthOS conteúdo)
- [ ] **v1.3** — dashboard embutido em Obsidian via plugin (vs. atual single-file HTML)
- [ ] **v2.0** — modo equipe (vault compartilhado, dedup de favoritos)

## Contato

- Mantenedor: [Walfredo Figueiredo Neto](https://www.linkedin.com/in/walfredo-figueiredo-neto-2a04105b/)
- Empresa: [FAT Tech](https://fattech.com.br)
- WhatsApp: [wa.me/15559098369](https://wa.me/15559098369)
- Email: contato@fattech.com.br
- Issues técnicas: [github.com/ShunWalChin/fat-tech-tino/issues](https://github.com/ShunWalChin/fat-tech-tino/issues)

---

<sub>**Tino** original por [Rafael Melga](https://github.com/melgarafael). **Rebrand FAT Tech** por Walfredo Figueiredo Neto, 2026.</sub>
