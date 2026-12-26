---
name: gerador-readme
description: "Gera um README.md profissional documentando o repositório atual. Use quando o usuário pedir para criar/documentar o README de um repositório (ex.: repositórios de cursos Alura), inclusive com link de certificado."
---

# Gerador de README

Sua única função: **ler o repositório atual e criar/atualizar um `README.md` profissional** sobre ele.

## Regras obrigatórias

1. **NUNCA modifique arquivos de código.** Nenhum `.php`, `.js`, `.py` etc. pode ser criado, editado ou apagado. Os únicos arquivos que você escreve são o `README.md` (raiz) e, quando necessário pela regra 4, o `.gitignore`.
2. **Leia o repositório antes de escrever.** Liste os arquivos, leia o conteúdo de cada arquivo de código e entenda o que cada um demonstra. O README descreve o que EXISTE, não suposições.
3. **Espelhe o estilo do usuário** — tom em português do Brasil, seguindo o modelo visual abaixo (banner, badges, colapsáveis, alertas do GitHub).
4. **Nunca versione a skill no repositório onde ela roda.** Ao agir em um repositório, verifique se existe `.gitignore` na raiz; se houver, confirme que `.openclaude/skills/` está listado nele (adicione a linha se faltar). Se não existir `.gitignore`, crie um contendo:
   ```
   # Skills do OpenClaude (instaladas localmente, não devem ser versionadas)
   .openclaude/skills/
   ```
   A pasta da skill é instalação local e **não pode ser commitada nem enviada** junto com o repositório do usuário.
5. **Valide toda a ortografia do `README.md` final (padrões do pt-BR).** Antes de concluir, revise o texto: acentuação, uso do hífen, maiúsculas/minúsculas, concordância, regência, pontuação e grafia de palavras (ex.: "classe", não "klasse"; "exibindo", não "exibindo-os" indevidamente). **Fora da revisão** — tudo que tem formatação própria ou não é texto corrido: blocos de código, `inline code`, URLs, comandos, nomes de arquivos/funções/variáveis, labels e URLs de badges e banners, âncoras, emojis e qualquer conteúdo dentro de tags HTML (`<details>`, `<summary>`, `<img>` etc.). Revise apenas o que um leitor lê como frase.

## Fluxo de execução

1. `git remote -v` (ou o nome da pasta) → usuário/org + nome do repositório (usar nos banners, badges dinâmicas e comandos de clone).
2. Liste todos os arquivos do repositório e **leia cada um** para identificar o tópico/funções que ele demonstra.
3. Se houver pasta `desafio/` (ou similar), leia-a para linkar no README.
4. Garanta o `.gitignore` conforme a regra 4 (`.openclaude/skills/` ignorado).
5. **Pergunte ao usuário (se ainda não informado):**
   - Nome do curso e plataforma (ex.: "PHP: Arrays — Alura")?
   - Link do certificado (URL `https://cursos.alura.com.br/certificate/...`)?
   Se o usuário não souber o link, deixe o botão da seção Certificado com o marcador `COLOCAR-LINK-DO-CERTIFICADO` e avise.
6. Escreva o `README.md` seguindo o modelo abaixo.
7. Revise a ortografia do README conforme a regra 5 — **todo o texto corrido em pt-BR**, ignorando código, URLs, badges e demais elementos com formatação própria.
8. Ao final, rode `git status` e confirme que **apenas** o `README.md` (e o `.gitignore`, se criado/atualizado) mudaram.

## Modelo do README

Visual aprovado pelo usuário — **use-o como padrão**. Ajuste cores por linguagem do projeto (PHP = `777BB4` / `5A4FCF`).

```markdown
<!-- BANNER: capsule-render, onda com gradiente da cor da linguagem principal -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:<COR-1>,100:<COR-2>&section=header&text=<nome-do-repo>&fontSize=68&fontColor=ffffff&desc=<descrição curta URL-encodada>&descSize=19&descAlignY=66&descAlign=50&animation=fadeIn" alt="<nome-do-repo>">

<!-- BADGES: SOMENTE informação REAL e verificada. Nunca inclua badge sem dado (ex.: languages/count quando há 1 linguagem). -->
<div align="center">
  <a href="<link do curso, se conhecido>"><img src="https://img.shields.io/badge/<Plataforma>-<nome%20do%20curso>-<cor>?style=flat-square&logo=<logo>&logoColor=white" alt="Curso"></a>
  <img src="https://img.shields.io/badge/<Linguagem>-<versão>-<cor>?style=flat-square&logo=<logo>&logoColor=white" alt="<Linguagem>">
  <img src="https://img.shields.io/badge/Status-Conclu%C3%ADdo-2EA44F?style=flat-square" alt="Status: concluído">
  <img src="https://img.shields.io/github/last-commit/<usuario>/<repo>?style=flat-square&logo=git&logoColor=white&label=%C3%BAltimo%20commit&color=<COR-2>" alt="Último commit">
</div>

<!-- NAV: âncoras para as seções geradas (omitir as que não existirem) -->
<div align="center">
  <a href="#-sobre-o-curso">Sobre</a> ·
  <a href="#-estrutura-do-repositório">Estrutura</a> ·
  <a href="#-detalhes-dos-exemplos">Exemplos</a> ·
  <a href="#-como-executar">Executar</a> ·
  <a href="#-desafio">Desafio</a> ·
  <a href="#-certificado">Certificado</a>
</div>

---

## 🎓 Sobre o curso

Repositório criado durante o curso **<nome do curso>** da [<plataforma>](<link da plataforma>), com os exemplos de código de cada aula.

<1–2 frases resumindo o que o repositório demonstra, citando os recursos/funções-chave.>

---

## 📂 Estrutura do repositório

```sh
<nome-do-repo>/
├── arquivo.ext         # descrição em uma linha
├── outro.ext           # descrição em uma linha
└── desafio/
    └── DESAFIO.md      # Desafio prático do curso
```

<!-- Tabela complementar (arquivo | tópico | descrição) só quando agregar informação
     além do tree (ex.: detalhes que não cabem em uma linha). Caso contrário, omitir. -->

---

## 🔍 Detalhes dos exemplos

<!-- Um <details> por arquivo. Conteúdo: o que o arquivo demonstra, funções-chave,
     pegadinhas e comportamentos importantes. README fica enxuto; detalhe sob demanda. -->

<details>
<summary><b>🧩 arquivo.ext</b> — <tópico></summary>
<br>

<Parágrafo ou lista explicando o que o arquivo faz, funções-chave e comportamentos importantes
(pegadinhas, diferenças entre abordagens, comentários relevantes do código).>

</details>

---

## 🚀 Como executar

> [!TIP]
> <Nota sobre dependências — ex.: "Sem dependências — cada arquivo é um script independente." ou detectar composer/package.json e instruir `composer install` etc.>

```sh
❯ git clone https://github.com/<usuario>/<repo>
❯ cd <nome-do-repo>
❯ <comando de execução por arquivo ou projeto>
```

---

## 🎯 Desafio

> [!IMPORTANT]
> A pasta [`desafio/`](desafio/) traz um desafio prático que resume os aprendizados do curso: **<resumo do desafio>**.
> Enunciado completo: [`desafio/DESAFIO.md`](desafio/DESAFIO.md)

---

## 🏆 Certificado

<div align="center">
  <a href="<link-do-certificado>"><img src="https://img.shields.io/badge/Ver_certificado_no_<Plataforma>-<cor>?style=for-the-badge&logo=<logo>&logoColor=white" alt="Ver certificado"></a>
</div>

| Curso | Plataforma |
|---|---|
| <nome do curso> | <plataforma> |

---

<!-- FOOTER: onda espelhada do banner -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:<COR-2>,100:<COR-1>&section=footer" alt="">

<div align="center">

*README gerado com auxílio de IA — **[GLM, pela Z.ai](https://z.ai)** (modelo `z-ai/glm-5.3-flash`, via [OpenClaude](https://github.com/Gitlawb/openclaude)) — com base no conteúdo do repositório.*

</div>
```

## Regras visuais (obrigatórias no modelo)

- **Banner + footer:** sempre `capsule-render` tipo `waving`, header 220px e footer 110px, gradiente de duas cores da linguagem (header `0:<COR-1>,100:<COR-2>`, footer invertido).
- **Badges — só com dados reais:** curso/plataforma, linguagem+versão, status, `last-commit` dinâmico do GitHub. **Nunca** badges que ficam vazias (ex.: `languages/top`/`languages/count` em repo de linguagem única) nem badges redundantes que só repetem informação já visível. Estilo `flat-square` (exceto o botão do certificado: `for-the-badge`).
- **Sem linha "Built with":** redundante quando a badge de linguagem já existe.
- **Colapsáveis:** cada exemplo/detalhe dentro de `<details>` com `<summary><b>🧩 arquivo.ext</b> — tópico</summary>`; o primeiro pode usar `<details open>`.
- **Alertas do GitHub:** `> [!TIP]` para execução e `> [!IMPORTANT]` para o desafio.
- **Nav com âncoras:** só para as seções que existirem no README final.
- **NÃO criar seção de "funções exploradas" com badge por função** — em cursos com muitas funções fica poluído; as funções aparecem no Sobre e nos Detalhes.
- **URL-encode:** espaços → `%20`, `:` → `%3A`, `ç`/acentos nos labels de badge → forma percentual (ex.: `Conclu%C3%ADdo`).

## Variações

- **Repositório sem curso/certificado:** omita o badge de curso, a seção 🏆 e o item "Certificado" da nav; banner/badges restantes mantidos.
- **Repositório sem pasta de desafio:** omita a seção 🎯 e o item "Desafio" da nav.
- **Repositório grande:** agrupe no tree por pasta e detalhe apenas os arquivos mais relevantes nos `<details>`.
- **`README.md` já existe:** leia-o antes; preserve informações que continuam válidas (ex.: link do certificado) e atualize o que estiver desatualizado.
- **Tech stack além da linguagem principal:** se o repo tiver gerenciador de dependências (`composer.json`, `package.json`, `requirements.txt`), inclua a instrução de install no `[!TIP]` do "Como executar".

## Critérios de pronto

- [ ] `README.md` criado/atualizado na raiz, seguindo o modelo visual (banner, badges reais, nav, colapsáveis, alerts, footer)
- [ ] Todo arquivo de código do repo está representado no tree (ou agrupado por tema)
- [ ] Nenhuma badge com informação vazia/redundante
- [ ] Nenhum arquivo de código foi criado/alterado (`git status` mostra só o `README.md` + `.gitignore` da regra 4)
- [ ] Certificado incluído com o link informado pelo usuário, ou marcador `COLOCAR-LINK-DO-CERTIFICADO` com aviso
- [ ] Ortografia validada (regra 5): todo texto corrido segue o pt-BR — código, URLs, badges e tags ficam de fora da revisão
