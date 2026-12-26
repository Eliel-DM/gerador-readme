# gerador-readme

Skill do [OpenClaude](https://github.com/Gitlawb/openclaude) com uma única função: **ler o repositório atual e gerar um `README.md` profissional sobre ele**.

Pensada para o fluxo de cursos (ex.: Alura): ao final de um curso, a skill documenta o repositório de estudos no mesmo padrão — badges, seções com emoji, tabela de arquivos, detalhes dos exemplos, seção de desafio e **link do certificado**.

## O que ela faz

- Lê todos os arquivos do repositório e entende o que cada um demonstra
- Gera/atualiza o `README.md` na raiz, em português do Brasil, com:
  - Badges (linguagem, curso, status)
  - 📋 Sobre o projeto · ⚙️ Requisitos · 📁 Estrutura de arquivos · 🔍 Detalhes dos exemplos · 🚀 Execução · 🎯 Desafio · 🏆 Certificado
- Pergunta o nome do curso/plataforma e o link do certificado (se não informados)
- **Nunca altera arquivos de código** — o único arquivo que ela escreve é o `README.md`

## Instalação

### Opção 1 — Via CLI (recomendado)

```bash
openclaude skills install https://github.com/Eliel-DM/gerador-readme
```

Ou a partir de uma cópia local:

```bash
git clone https://github.com/Eliel-DM/gerador-readme
openclaude skills install ./gerador-readme
```

### Opção 2 — Manual (copiar a pasta)

A skill fica em uma pasta com o `SKILL.md` dentro. Basta copiá-la para o diretório de skills:

**Por projeto** (fica dentro do repositório, disponível só nele):

```
<seu-repo>/.openclaude/skills/gerador-readme/SKILL.md
```

**Global** (disponível em todos os projetos do usuário):

```
~/.openclaude/skills/gerador-readme/SKILL.md
```

No Windows: `C:\Users\<voce>\.openclaude\skills\gerador-readme\SKILL.md`

Comando de cópia:

```bash
git clone https://github.com/Eliel-DM/gerador-readme
mkdir -p ~/.openclaude/skills
cp -r gerador-readme ~/.openclaude/skills/
```

### Verificar a instalação

```bash
openclaude skills list      # deve listar "gerador-readme" como enabled
openclaude skills validate /caminho/da/pasta   # valida o SKILL.md
```

## Uso

Em um repositório (ex.: de um curso recém-concluído), peça ao OpenClaude:

> Gere o README deste repositório. Curso: **PHP: Arrays — Alura**. Certificado: `https://cursos.alura.com.br/certificate/<id>`

Ou apenas:

> Gere o README deste repositório

— a skill perguntará o curso e o certificado que faltarem.

## Documentação e instalação

- 📘 [Documentação completa](docs/DOCUMENTACAO.md) — funcionamento, regras, estrutura do README gerado e exemplos de uso
- 📦 [Guia de instalação](docs/INSTALACAO.md) — como instalar (CLI ou manual), verificar, atualizar e desinstalar

## Estrutura

```
gerador-readme/
├── SKILL.md              # a skill (frontmatter + instruções + modelo de README)
└── docs/
    ├── DOCUMENTACAO.md   # documentação completa da skill
    └── INSTALACAO.md     # guia de instalação
```

## Aviso

> ⚠️ Skill de confiança **local** — revise o `SKILL.md` antes de instalar conteúdo de terceiros.
>
> 🎨 Modelo visual inspirado no projeto [readme-ai](https://github.com/eli64s/readme-ai) — adaptado para o fluxo de cursos (pt-BR, certificado, desafio).

---

README gerado com auxílio de IA (OpenClaude).
