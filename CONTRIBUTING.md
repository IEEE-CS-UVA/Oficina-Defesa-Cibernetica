# 🤝 Guia de Contribuição

Este documento reúne as principais práticas que vamos seguir durante o desenvolvimento da **Oficina de Defesa Cibernética para Universitários** (*Capítulo Estudantil IEEE Computer Society (CS) da UVA — Campus Tijuca*).

O objetivo não é criar burocracia, mas facilitar a colaboração, manter o repositório organizado e evitar conflitos de arquivos.

---

## 🌳 Fluxo de trabalho

### Branch `main`

A branch `main` reúne apenas os materiais revisados e prontos para uso nos 3 sábados da oficina.

> **Nunca desenvolva ou edite diretamente na `main`.**

---

### Branches de desenvolvimento

Cada entrega deve ser desenvolvida em uma branch própria:

```text
feat/slides-dia-1
feat/desafios-offline-ctf
docs/checklist-tijuca
docs/candidatura-oca
fix/roteiro-homelab
style/apresentacao-html
```

| Prefixo | Quando utilizar |
| :--- | :--- |
| `feat/` | Novo slide HTML, roteiro de aula ou desafio offline do Mini-CTF |
| `docs/` | Planejamento, checklists, formulários Pré/Pós ou candidatura OCA |
| `fix/` | Correção de texto, comandos de Home Lab ou links quebrados |
| `style/` | Ajustes visuais nos slides HTML ou formatação Markdown |

---

## 🔄 Antes de começar

Antes de começar, confira a branch e atualize seu repositório local:

```bash
git status --short --branch
git branch --show-current
git fetch origin
git log --oneline HEAD..origin/main
```

---

## ✅ Commits e Padrão (Conventional Commits)

Faça commits pequenos e frequentes a cada etapa concluída:

```text
tipo(escopo): descrição curta

feat(material-oficina): adiciona roteiro de Home Lab do Dia 1
feat(material-oficina): inclui desafios offline do Mini-CTF (Dia 3)
docs(docs): atualiza checklist do Campus Tijuca
docs(candidatura-oca): adiciona rascunho da inscrição
style(apresentacoes): ajusta layout dos slides HTML
fix(material-oficina): corrige comandos do Dia 3
```

---

## 📂 Organização das Pastas

Salve cada arquivo exclusivamente na sua pasta correspondente:

* `docs/` → Planejamento do evento (Campus Tijuca), formulários Pré/Pós e checklist geral.
* `apresentacoes/` → Slides interativos em HTML.
* `material-oficina/` → Roteiros dos 3 sábados e pacotes offline do Mini-CTF.
* `candidatura-oca/` → Documento de inscrição, evidências ODS 4 e checklist do prazo (31/01).

---

## 📤 Push e Pull Request (PR)

Antes de enviar sua branch (`git push origin nome-da-branch`) e abrir um **Pull Request** para a `main`, confira:

* Apenas os arquivos da sua tarefa foram alterados e estão na pasta certa
* Os slides HTML abrem normalmente no navegador e os desafios do Dia 3 funcionam **sem internet**
* **Nenhum dado pessoal de inscritos** (e-mails, telefones ou respostas individuais) está no commit

Ao abrir o Pull Request, descreva de forma simples **o que foi desenvolvido ou alterado** e **qual pasta foi impactada**.

---

## 🎯 Nosso objetivo

Mais importante do que acumular arquivos é construir um material claro, acessível e bem estruturado que qualquer pessoa consiga entender e aproveitar.

Vamos priorizar:

* Clareza
* Organização
* Acolhimento para iniciantes
* Aprendizado na prática

---

##  Filosofia do projeto

<img align="right" src="https://upload.wikimedia.org/wikipedia/commons/2/21/IEEE_logo.svg" alt="IEEE Logo" width="180" />

Errar faz parte do processo.

Se tiver dúvidas, pergunte.

Se encontrar uma melhoria, compartilhe.

Se puder ajudar alguém, ajude.

Nosso objetivo é evoluir juntos enquanto construímos um projeto bem estruturado no **Capítulo Estudantil IEEE Computer Society (CS) da UVA**.

<br clear="both" />
