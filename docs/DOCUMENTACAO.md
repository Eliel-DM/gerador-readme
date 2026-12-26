# 📘 Documentação — gerador-readme

Documentação completa da skill `gerador-readme` do [OpenClaude](https://github.com/Gitlawb/openclaude).

---

## Sobre a skill

A `gerador-readme` tem **uma única função**: ler o repositório atual e criar/atualizar um `README.md` profissional sobre ele.

> 🎨 **Referência de design:** o modelo visual da skill (banner, badges, colapsáveis, alertas) foi inspirado nas convenções do projeto [readme-ai](https://github.com/eli64s/readme-ai), avaliado e adaptado com aprovação do usuário em 2026-12-26.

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
| 6 | Revisa a ortografia do README (regra 5) — texto corrido em pt-BR, fora do escopo: código, URLs, badges, tags |
| 7 | Roda `git status` e confirma que **apenas** o `README.md` mudou |

---

## Regras garantidas

- 🚫 **Nunca modifica arquivos de código** — nenhum `.php`, `.js`, `.py` etc. é criado, editado ou apagado. O único arquivo escrito é o `README.md`.
- 📖 **Descreve o que existe** — o README reflete o conteúdo real do repositório, sem suposições.
- 🇧🇷 **Padrão do usuário** — badges, seções com emoji, tabelas e texto em português do Brasil.
- 🔒 **Nunca se versiona no repo alvo** — antes de agir, garante que `.openclaude/skills/` está no `.gitignore` do repositório (cria o `.gitignore` se não existir). A skill é instalação local e nunca é commitada nem enviada com o repo do usuário.
- ✍️ **Revisão ortográfica pt-BR** — antes de concluir, valida acentuação, hifenização, concordância, regência e pontuação de todo o texto corrido do README. **Excluídos da revisão**: blocos de código, `inline code`, URLs, comandos, nomes de arquivos/funções, labels/URLs de badges e banners, âncoras, emojis e conteúdo dentro de tags HTML.

---

## Estrutura do README gerado

Visual aprovado pelo usuário (inspirado em convenções do [readme-ai](https://github.com/eli64s/readme-ai)):

```
[capsule-render] banner "waving" — gradiente da cor da linguagem, título + descrição
[badges]         SOMENTE dados reais: curso/plataforma · linguagem+versão · status
                 · last-commit (dinâmica do GitHub) — estilo flat-square
[nav]            âncoras clicáveis para as seções geradas
🎓 Sobre o curso      → origem e conteúdo do repo
📂 Estrutura          → ASCII tree (├── └──) com descrição em 1 linha por arquivo
🔍 Detalhes           → um <details> colapsável por arquivo (funções, pegadinhas)
🚀 Como executar      → clone + comandos, com alerta > [!TIP] sobre dependências
🎯 Desafio            → link para desafio/DESAFIO.md, com alerta > [!IMPORTANT] (se existir)
🏆 Certificado        → botão for-the-badge + tabela curso/plataforma
[capsule-render] footer "waving" espelhado do banner
> nota de rodapé: modelo de IA exato usado (ex.: GLM z-ai/glm-5.3-flash, via OpenClaude)
```

### Regras visuais

- **Badges com dado real apenas** — nunca badge vazia (`languages/count` em repo de 1 linguagem) nem redundante (linha "Built with" quando a badge de linguagem já existe).
- **Sem seção de "funções exploradas"** com badge por função — poluído em cursos longos; funções aparecem no Sobre e nos Detalhes.
- **Detalhes colapsáveis** (`<details><summary>`) mantêm o README enxuto.
- **Alertas nativos do GitHub** (`[!TIP]`, `[!IMPORTANT]`) em execução e desafio.
- **URL-encode obrigatório** nos labels (espaços, acentos, `:`).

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

- [ ] `README.md` criado/atualizado na raiz, no modelo visual aprovado (banner, badges reais, nav, colapsáveis, alerts, footer)
- [ ] Nenhuma badge com informação vazia/redundante
- [ ] Todos os arquivos de código representados no tree/detalhes
- [ ] `git status` mostra apenas `README.md` (e `.gitignore` da regra 4) como alteração
- [ ] Certificado com link informado (ou marcador `COLOCAR-LINK-DO-CERTIFICADO` + aviso)
- [ ] Footer declara o modelo de IA exato usado (nome + versão)
- [ ] Ortografia validada em pt-BR (texto corrido apenas — código, URLs e badges ficam de fora)

---

## Código-fonte

O corpo da skill está em [`SKILL.md`](../SKILL.md) na raiz deste repositório.

> ⚠️ README gerado com auxílio de IA (OpenClaude).
