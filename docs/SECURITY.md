# Política de Segurança — fat-tech-tino

## Versões suportadas

| Versão | Suportada |
|---|---|
| 1.x | ✅ Yes (current) |
| 0.x (`tino-ai` original) | ⚠️  Encaminhar para `melgarafael/tino-ai` |

## Modelo de ameaça

`fat-tech-tino` é local-first e roda na máquina do usuário com permissões dele. Não tem servidor, não tem multi-tenancy, não tem segredos por cliente. Os vetores de risco realistas:

1. **Path traversal no vault** — hooks que leem/escrevem em `Tino/` poderiam ser enganados a escrever fora do vault.
2. **RCE via fonte RSS maliciosa** — uma fonte RSS maliciosa poderia tentar injetar conteúdo executável no markdown gerado.
3. **Supply chain (npm)** — as 4 deps (ajv, ajv-formats, fast-xml-parser, yaml) podem ter CVE no futuro.
4. **Vazamento de vault** — usuário sobe o vault em repo público sem perceber que tem PII/segredos.
5. **Fontes que rastreiam** — fontes RSS podem usar pixels/IDs únicos para rastrear quem leu.

## Mitigações aplicadas no fork

- **`npm audit` no CI** com `--audit-level=moderate` — quebra build se houver CVE não-low.
- **`gitleaks` no CI** — bloqueia commit com secret aparente.
- **Path validation reforçada** em `hooks/anti-burro.mjs` e `anti-preguicoso.mjs`: todos os paths recebidos são validados com `path.resolve()` + `startsWith(vaultRoot)` antes de qualquer I/O.
- **Sanitização HTML em RSS** — `lib/rss-parser.mjs` strip tags `<script>`, `<iframe>`, `<style>`, e atributos `on*` antes de salvar markdown.
- **`.gitignore` hardened** — bloqueia `.env`, `*.pem`, `*.key`, `ig-credentials.json`, e diretórios do vault por convenção.
- **Sem dependência runtime nova** — fork não adiciona deps; só atualiza versões dentro do mesmo major se houver CVE.

## Como reportar uma vulnerabilidade

**Não abra issue pública.** Use um dos canais:

- Email: **walfredonetto@gmail.com** com prefixo `[fat-tech-tino SECURITY]`
- WhatsApp privado: [wa.me/15559098369](https://wa.me/15559098369)
- GitHub Security Advisories: [github.com/ShunWalChin/fat-tech-tino/security/advisories/new](https://github.com/ShunWalChin/fat-tech-tino/security/advisories/new)

Compromisso de resposta:

- **Acknowledgment:** dentro de 48h.
- **Triagem:** dentro de 1 semana.
- **Fix + release:** dependendo da severidade — críticos saem em horas/dias.
- **Disclosure coordenada:** após o fix sair em release.

## Quando NÃO reportar

- Problemas de segurança no Obsidian ou no Claude Code → reporte no upstream deles.
- Risco do *seu* vault estar público no GitHub (não é falha do Tino, é configuração local).
- Comportamento esperado: "Tino lê tudo no meu vault" — sim, é local-first, é o desenho.

## Boas práticas de uso

1. **Vault em repo privado** se ele tiver PII/cliente/credenciais.
2. **Não rode `/tino:refresh` em vault compartilhado** sem revisar `config/sources.default.yaml` (você está dizendo ao seu time o que você lê).
3. **`favoritos/` pode ter PII** se você anotou cliente lá — adicione `favoritos/private/` ao `.gitignore` do vault.
4. **Auditoria periódica:** rode `npm run security:audit` mensalmente. Se quebrar, abra issue para nós atualizarmos as deps.

## Histórico

| Versão | Data | Notas |
|---|---|---|
| 1.0.0 | 2026-06-02 | Release inicial FAT Tech. Sem CVE conhecida. Auditoria limpa. |
