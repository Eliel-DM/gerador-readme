---
name: gerador-readme
description: Gera um README.md profissional documentando o repositório atual. Use quando o usuário pedir para criar/documentar o README de um repositório (ex.: repositórios de cursos Alura), inclusive com link de certificado.
---

# Gerador de README

Sua única função: **ler o repositório atual e criar/atualizar um `README.md` profissional** sobre ele.

## Regras obrigatórias

1. **NUNCA modifique arquivos de código.** Nenhum `.php`, `.js`, `.py` etc. pode ser criado, editado ou apagado. O único arquivo que você escreve é o `README.md` (na raiz do repositório).
2. **Leia o repositório antes de escrever.** Liste os arquivos, leia o conteúdo de cada arquivo de código e entenda o que cada um demonstra. O README descreve o que EXISTE, não suposições.
3. **Espelhe o estilo do usuário** — badges, seções com emoji, tabelas, tom em português do Brasil (modelo de seções abaixo).
4. **Nunca versione a skill no repositório onde ela roda.** Ao agir em um repositório, verifique se existe `.gitignore` na raiz; se houver, confirme que `.openclaude/skills/` está listado nele (adicione a linha se faltar). Se não existir `.gitignore`, crie um contendo:
   ```
   # Skills do OpenClaude (instaladas localmente, não devem ser versionadas)
   .openclaude/skills/
   ```
   A pasta da skill é instalação local e **não pode ser commitada nem enviada** junto com o repositório do usuário.

## Fluxo de execução

1. `git remote -v` (ou o nome da pasta) → nome do repositório.
2. Liste todos os arquivos do repositório e **leia cada um** para identificar o tópico/funções que ele demonstra.
3. Se houver pasta `desafio/` (ou similar), leia-a para linkar no README.
4. **Pergunte ao usuário (se ainda não informado):**
   - Nome do curso e plataforma (ex.: "PHP: Arrays — Alura")?
   - Link do certificado (URL `https://cursos.alura.com.br/certificate/...`)?
   Se o usuário não souber o link, deixe a seção Certificado com um marcador `<link-do-certificado>` e avise.
5. Escreva o `README.md` seguindo o modelo abaixo.
6. Ao final, rode `git status` e confirme que **apenas** o `README.md` mudou.

## Modelo do README

```markdown
# <nome-do-repo>

<div align="center">

![Linguagem](https://img.shields.io/badge/<Linguagem>-<versão>-<cor>?logo=<logo>&logoColor=white&style=for-the-badge)
![Curso](https://img.shields.io/badge/<Plataforma>-<nome%20do%20curso>-1E90FF?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-success?style=for-the-badge)

</div>

> <Descrição curta do curso/projeto — copie da descrição do repositório no GitHub se existir.>

---

## 📋 Sobre o projeto

<2–3 frases: origem (curso), o que o repositório contém, como os arquivos se organizam.>

---

## ⚙️ Requisitos

- **<Linguagem> <versão mínima>** (<por quê, se aplicável>)
- Execução em linha de comando: `<comando de execução>`

---

## 📁 Estrutura de arquivos

| Arquivo | Tópico | Descrição |
|---|---|---|
| [`arquivo.ext`](arquivo.ext) | <tópico da aula> | <o que o arquivo demonstra, com as funções/recursos usados> |

---

## 🔍 Detalhes dos exemplos

### `arquivo.ext`
<Parágrafo ou lista explicando o que o arquivo faz, funções-chave e comportamentos importantes
(pegadinhas, diferenças entre abordagens, comentários relevantes do código).>

<Repetir para cada arquivo. Usar tabelas quando houver comparações.>

---

## 🚀 Execução dos exemplos

```bash
<um comando por arquivo>
```

---

## 🎯 Desafio

A pasta [`desafio/`](desafio/) contém um desafio prático que resume os aprendizados do curso: **<resumo do desafio>**.

➡️ Enunciado completo em [`desafio/desafio.md`](desafio/desafio.md)

<(Se houver solução no repositório, listar em tabela "Arquivo | Papel". Se não houver, omitir esta subseção.)>

---

## 🏆 Certificado

| Curso | Plataforma | Certificado |
|---|---|---|
| <nome do curso> | <plataforma> | [Ver certificado](<link-do-certificado>) |

---

> ⚠️ README gerado com auxílio de IA (OpenClaude) com base no conteúdo do repositório.
```

## Variações

- **Repositório sem curso/certificado:** omita os badges de curso/status e a seção 🏆; mantenha o restante.
- **Repositório sem pasta de desafio:** omita a seção 🎯.
- **Repositório grande:** agrupe arquivos por tema na "Estrutura de arquivos" e detalhe apenas os mais relevantes em "Detalhes dos exemplos".
- **`README.md` já existe:** leia-o antes; preserve informações que continuam válidas (ex.: link do certificado) e atualize o que estiver desatualizado.

## Critérios de pronto

- [ ] `README.md` criado/atualizado na raiz, seguindo o modelo
- [ ] Todo arquivo de código do repo está representado na tabela de estrutura (ou agrupado por tema)
- [ ] Nenhum arquivo de código foi criado/alterado (`git status` mostra só o `README.md`)
- [ ] Certificado incluído com o link informado pelo usuário, ou marcador com aviso
