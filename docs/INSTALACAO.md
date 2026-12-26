# 📦 Instalação — gerador-readme

Guia de instalação da skill `gerador-readme` no [OpenClaude](https://github.com/Gitlawb/openclaude).

---

## Pré-requisitos

- OpenClaude CLI instalado (`openclaude --version` para confirmar)
- Git (para as opções que clonam o repositório)

---

## Opção 1 — Via CLI (recomendado)

```bash
openclaude skills install https://github.com/Eliel-DM/gerador-readme
```

Ou a partir de uma cópia local:

```bash
git clone https://github.com/Eliel-DM/gerador-readme
openclaude skills install ./gerador-readme
```

O instalador copia a pasta da skill para o diretório de skills e a habilita.

---

## Opção 2 — Manual (copiar a pasta)

A skill é uma pasta com o `SKILL.md` dentro. Copie para um dos locais abaixo:

### Por projeto (recomendado para testes)

Fica dentro do repositório e fica disponível apenas nele:

```
<seu-repo>/.openclaude/skills/gerador-readme/SKILL.md
```

### Global (disponível em todos os projetos)

```
~/.openclaude/skills/gerador-readme/SKILL.md
```

No Windows: `C:\Users\<voce>\.openclaude\skills\gerador-readme\SKILL.md`

Comando de cópia (a partir de um clone do repo):

```bash
git clone https://github.com/Eliel-DM/gerador-readme
mkdir -p ~/.openclaude/skills
cp -r gerador-readme ~/.openclaude/skills/
```

---

## Verificar a instalação

```bash
# Lista as skills instaladas — gerador-readme deve aparecer como "enabled"
openclaude skills list

# Valida o SKILL.md
openclaude skills validate /caminho/da/pasta/gerador-readme
```

---

## Desinstalar

```bash
openclaude skills uninstall gerador-readme
```

(ou apague manualmente a pasta `gerador-readme` do diretório de skills)

---

## Atualizar

```bash
git clone https://github.com/Eliel-DM/gerador-readme
openclaude skills install ./gerador-readme
```

Reinstalar por cima atualiza a skill para a versão mais recente.

---

## Aviso de confiança

> ⚠️ Skills instaladas localmente têm tier de confiança **"local"** — o OpenClaude exibe um aviso para revisar o `SKILL.md` antes de usar. Revise o conteúdo antes de instalar skills de terceiros.

---

> ⚠️ README gerado com auxílio de IA (OpenClaude).
