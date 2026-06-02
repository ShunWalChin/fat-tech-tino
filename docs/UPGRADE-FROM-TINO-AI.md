# Upgrade — de `tino-ai` (upstream) para `fat-tech-tino`

> Você já usa o `tino-ai` original do Rafael Melga e quer migrar para o `fat-tech-tino`. Este guia leva 5 minutos.

---

## TL;DR

Seu vault Obsidian e o `Tino/_perfil.md` que você já tem são **compatíveis**. Você não perde nada. Os comandos `/tino:setup`, `/tino:refresh`, `/tino:deep-dive` continuam com os mesmos nomes.

A migração troca apenas:

- O caminho do skill do Claude Code (`~/.claude/skills/tino-ai` → `~/.claude/skills/fat-tech-tino`)
- O remote do git no clone local (`melgarafael/tino-ai` → `ShunWalChin/fat-tech-tino`)

## Passo a passo

### 1. Backup (opcional mas recomendado)

```bash
cp -r ~/Obsidian/Meu-Vault/Tino ~/Obsidian/Meu-Vault/Tino.backup-pre-fattech
```

### 2. Desinstalar o tino-ai original

```bash
# Onde quer que esteja o seu clone do tino-ai
cd /caminho/para/tino-ai
./uninstall.sh
```

Isso remove `~/.claude/skills/tino-ai`. Seu vault Obsidian fica intacto.

### 3. Instalar o fat-tech-tino

```bash
cd ~/repos          # ou onde você guarda repos
git clone https://github.com/ShunWalChin/fat-tech-tino.git
cd fat-tech-tino
./install.sh
```

O `install.sh` cria `~/.claude/skills/fat-tech-tino` apontando pro seu clone.

### 4. Apontar para o seu vault existente

```bash
/tino:setup ~/Obsidian/Meu-Vault
```

O setup detecta que `Tino/_perfil.md` já existe e **não sobrescreve**. Só atualiza `Tino/_config.md` se necessário (versão, sources, etc.).

### 5. Rodar refresh para validar

```bash
/tino:refresh
```

Se você ver novidades novas em `Tino/novidades/`, está tudo certo.

## Diferenças que você vai perceber

| Aspecto | tino-ai | fat-tech-tino |
|---|---|---|
| Saída do `/tino:refresh` | Mesma | Mesma |
| Schema do `_perfil.md` | igual | igual |
| Schema das novidades | igual | igual |
| Comando dos hooks | `tino:*` | `tino:*` (preservado) |
| Dashboard HTML | mesmo | mesmo + badge FAT Tech no footer |
| Versão de Node mínima | 20 | 20 (com `.nvmrc` agora) |
| CI checks adicionais | npm test | npm test + audit + gitleaks |

## Rollback

Se algo der errado e você quiser voltar:

```bash
cd /caminho/para/fat-tech-tino
./uninstall.sh

cd /caminho/para/seu/tino-ai
./install.sh
```

O vault não é tocado em nenhum dos lados.

## Coexistência (rodar os 2 lado a lado)

É possível, mas exige editar `~/.claude/skills/`. O Claude Code não tem suporte first-class pra 2 skills com `/tino:*` namespace. Recomendamos escolher um.

## Por que migrar?

Sem hype — os ganhos honestos do fork são:

1. **Manutenção contínua** — fork ativo, vai receber updates.
2. **Segurança auditada** — `npm audit` + `gitleaks` no CI.
3. **Doc PT-BR profunda** — `USE-CASES-FAT-TECH.md`, `SECURITY.md`, este arquivo.
4. **Integração com `fat-tech-growthOS`** — futuro próximo, loop curadoria → produção.

Se o `tino-ai` original tá te servindo bem e você não precisa do acima, **fica nele**. Não é vergonha — é local-first, qualquer um dos dois roda 100% offline.

## Reportar problemas

- Bug genérico do Tino (existia no original): abra issue em ambos os repos
- Bug específico do fork (algo que mudou na migração): só no fork: [github.com/ShunWalChin/fat-tech-tino/issues](https://github.com/ShunWalChin/fat-tech-tino/issues)
- Dúvida operacional: WhatsApp FAT Tech [wa.me/15559098369](https://wa.me/15559098369)
