# 📘 Documentação — gerador-readme

Documentação completa da skill `gerador-readme` do [OpenClaude](https://github.com/Gitlawb/openclaude).

---

## Sobre a skill

A `gerador-readme` tem **uma única função**: ler o repositório atual e criar/atualizar um `README.md` profissional sobre ele.

Foi criada para o fluxo de estudos em cursos (ex.: Alura): ao final de um curso, o repositório de exercícios é documentado sempre no mesmo padrão, incluindo o **link do certificado** do curso concluído.

---

## O que ela faz

| Etapa | Ação |
|---|---|
| 1 | Identifica o repositório (`git remote -v` ou nome da pasta) |
| 2 | Lista **todos** os arquivos e lê cada um para entender o que demonstra |
| 3 | Se existir pasta `desafio/`, lê para linkar no README |
| 4 | Pergunta ao usuário: nome do curso/plataforma e link do certificado (se não informados) |
| 5 | Escreve o `README.md` na raiz seguindo o modelo padrão |
| 6 | Roda `git status` e confirma que **apenas** o `README.md` mudou |

---

## Regras garantidas

- 🚫 **Nunca modifica arquivos de código** — nenhum `.php`, `.js`, `.py` etc. é criado, editado ou apagado. O único arquivo escrito é o `README.md`.
- 📖 **Descreve o que existe** — o README reflete o conteúdo real do repositório, sem suposições.
- 🇧🇷 **Padrão do usuário** — badges, seções com emoji, tabelas e texto em português do Brasil.
- 🔒 **Nunca se versiona no repo alvo** — antes de agir, garante que `.openclaude/skills/` está no `.gitignore` do repositório (cria o `.gitignore` se não existir). A skill é instalação local e nunca é commitada nem enviada com o repo do usuário.

---

## Estrutura do README gerado

```
# <nome-do-repo>
[badges: linguagem · curso · status]
> descrição curta do curso/projeto

📋 Sobre o projeto        → origem e conteúdo do repo
⚙️ Requisitos             → versão mínima e como executar
📁 Estrutura de arquivos  → tabela: arquivo | tópico | descrição
🔍 Detalhes dos exemplos  → explicação por arquivo (funções, pegadinhas)
🚀 Execução dos exemplos  → comandos prontos
🎯 Desafio                → link para desafio/desafio.md (se existir)
🏆 Certificado            → tabela com curso, plataforma e link do certificado
> nota de rodapé (README gerado com auxílio de IA)
```

---

## Variações

- **Sem curso/certificado:** omite badges de curso/status e a seção 🏆.
- **Sem pasta de desafio:** omite a seção 🎯.
- **Repositório grande:** agrupa arquivos por tema e detalha só os mais relevantes.
- **`README.md` já existe:** é lido antes; informações válidas (ex.: certificado) são preservadas.

---

## Exemplos de uso

Completos:

> Gere o README deste repositório. Curso: **PHP: Arrays — Alura**. Certificado: `https://cursos.alura.com.br/certificate/<id>`

Mínimo (a skill pergunta o que faltar):

> Gere o README deste repositório

---

## Critérios de pronto

- [ ] `README.md` criado/atualizado na raiz, no modelo padrão
- [ ] Todos os arquivos de código representados na estrutura
- [ ] `git status` mostra apenas o `README.md` como alteração
- [ ] Certificado com link informado (ou marcador `<link-do-certificado>` + aviso)

---

## Código-fonte

O corpo da skill está em [`SKILL.md`](../SKILL.md) na raiz deste repositório.

> ⚠️ README gerado com auxílio de IA (OpenClaude).
