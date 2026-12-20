# 🤖 DIO Agent

> Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me).

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar, praticar e planejar a sua carreira.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu mentor está pronto para usar.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo. É a diferença entre alguém que explica o caminho e alguém que caminha junto com você.
- 🖥️ **Harness:** é o programa onde o agente roda. O agente é o mentor, e o harness é a sala onde vocês se encontram. O mesmo mentor atende em salas diferentes, por isso o DIO Agent funciona em vários harnesses.
- 🧩 **Skill:** é uma habilidade do agente, descrita em um guia passo a passo. Você não precisa chamar a skill: o agente percebe o que você precisa e usa a certa sozinho.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um harness

Recomendamos o **Google Antigravity**, que tem limites de uso generosos para quem está começando. Mas qualquer harness da lista funciona: escolha um e siga a instalação da documentação oficial dele.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o DIO Agent e abra no harness

Baixe este repositório do jeito mais simples para você:

- **Com Git:** no terminal, rode `git clone https://github.com/digitalinnovationone/dio-agent.git`
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md` (pelo Git, ela se chama `dio-agent`; pelo .zip, `dio-agent-main`). O harness lê esse arquivo sozinho, e o agente já sabe quem é: o seu mentor de estudos da DIO.

### 3️⃣ Converse

Fale naturalmente, com as suas palavras. Nas primeiras vezes, vale usar um dos [modelos de prompt](#-modelos-de-prompt) abaixo: quanto mais contexto você dá, melhor o agente ajuda.

---

## 🧩 As skills do agente

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

---

## 📝 Modelos de prompt

Copie, preencha o que está entre colchetes e envie. Não precisa de formato perfeito: o agente pede mais detalhes se precisar.

**🗺️ Plano de estudos**

```
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- O que já tenho: [um plano de ação ou de estudos, se tiver]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

**🔓 Destravar desafio**

```
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou, no Desafio de Projeto, o link do repositório do desafio]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou o link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

**💡 Explicar conceito**

```
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

**🧭 Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

---

## 🔄 Mantenha o DIO Agent atualizado

O DIO Agent evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o .zip, baixe de novo.

---

## 🗂️ Estrutura do repositório

```
dio-agent/
├── README.md                Este guia
├── AGENTS.md                Definição do agente (lida pelo harness)
├── CLAUDE.md                Atalho para o Claude Code
├── agent/
│   ├── persona.md           A personalidade e o tom do agente
│   └── knowledge/           O que o agente sabe sobre a DIO
├── skills/                  Uma pasta por skill, cada uma com o seu SKILL.md
└── docs/
    ├── glossary.md          Glossário de termos
    └── youcom-mcp.md        Como conectar a busca do You.com
```

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## 💬 Sobre este projeto

O DIO Agent foi criado para acompanhar você nos Bootcamps e Formações da DIO. A ideia é simples: aprender na era da IA fica mais fácil quando você tem um mentor disponível a qualquer hora.

---

# 🛡️ GuardAI: Agente Inteligente de Cibersegurança

## 📌 Sobre o Projeto

Este projeto foi desenvolvido como parte do Bootcamp Santander Cibersegurança da DIO.

O objetivo foi especializar o DIO Agent para auxiliar na identificação de vulnerabilidades, avaliação de riscos e recomendação de medidas de segurança.

A especialização foi realizada por meio de arquivos Markdown, sem necessidade de treinar um modelo de inteligência artificial.

## 🎯 Objetivos

- Especializar um agente de IA em cibersegurança.
- Criar uma habilidade de análise de vulnerabilidades.
- Adicionar conhecimentos sobre segurança da informação.
- Personalizar o comportamento do agente.
- Documentar medidas de prevenção e correção.

## 🛠️ Tecnologias

- Inteligência Artificial
- Markdown
- GitHub
- DIO Agent
- Hermes (ambiente de execução indicado no desafio)

## 📂 Arquivos Criados e Modificados

### Arquivos criados

**1. `skills/vulnerability-analysis/SKILL.md`**

Define o processo utilizado pelo agente para analisar vulnerabilidades e recomendar correções.

**2. `skills/vulnerability-analysis/README.md`**

Documenta o funcionamento da habilidade de cibersegurança.

**3. `agent/knowledge/security-basics.md`**

Apresenta conceitos de vulnerabilidade, ameaça, risco, confidencialidade, integridade e disponibilidade.

### Arquivos modificados

**4. `agent/persona.md`**

Adiciona orientações para que o agente atue como assistente educacional de cibersegurança.

**5. `AGENTS.md`**

Registra a nova habilidade de análise de vulnerabilidades.

## 🔎 Como o GuardAI Deve Funcionar

O agente foi configurado para seguir estas etapas:

1. Compreender o contexto apresentado.
2. Identificar possíveis vulnerabilidades.
3. Avaliar impacto e probabilidade.
4. Classificar a severidade.
5. Recomendar correções.
6. Orientar a validação das medidas de segurança.

## 💻 Como Executar o Agente

O projeto utiliza o DIO Agent como base.

Para executar o agente, é necessário:

1. Instalar um ambiente compatível com o padrão AGENTS.md, como o Hermes.
2. Baixar ou clonar este repositório.
3. Abrir um terminal na pasta principal do projeto.
4. Iniciar o agente conforme a documentação do ambiente escolhido.
5. Solicitar uma análise de vulnerabilidade em um laboratório autorizado.

O arquivo `AGENTS.md` contém as instruções gerais, enquanto o arquivo `SKILL.md` define o processo de análise.

## 🛡️ Melhoria Implementada

A principal melhoria foi a criação da habilidade `vulnerability-analysis`.

Ela permite orientar o agente a estruturar análises defensivas, considerando:

- Identificação de vulnerabilidades.
- Avaliação de riscos.
- Classificação de severidade.
- Recomendações de correção.
- Boas práticas de segurança.

## 🧪 Exemplo de Teste Planejado

**Pergunta sugerida:**

"Tenho uma aplicação de laboratório que utiliza consultas SQL construídas diretamente com entradas do usuário. Quais são os riscos?"

**Comportamento esperado:**

O agente deverá:

1. Solicitar informações sobre o ambiente.
2. Identificar o risco de SQL Injection.
3. Explicar possíveis consequências.
4. Recomendar consultas parametrizadas.
5. Orientar como validar a correção.

## 📊 Resultados

Foram criados e atualizados os arquivos necessários para documentar a especialização do DIO Agent em cibersegurança.

A habilidade de análise de vulnerabilidades foi registrada na configuração do agente.

Até o momento, não foram realizados testes de execução com o Hermes.

Portanto, os comportamentos apresentados representam o funcionamento esperado, e não resultados de testes práticos.

## 📚 Conclusão

O projeto permitiu compreender como agentes de inteligência artificial podem ser especializados utilizando arquivos de instruções e conhecimento.

A criação do GuardAI demonstra uma aplicação educacional da inteligência artificial na análise defensiva de vulnerabilidades.

A experiência também reforça a importância de documentar processos de segurança e desenvolver soluções responsáveis.

## 📖 Referências

- *Um link potencialmente inseguro foi removido*
- *Um link potencialmente inseguro foi removido*
- *Um link potencialmente inseguro foi removido*

---

**Projeto educacional desenvolvido para o Bootcamp Santander Cibersegurança da DIO.**

Bons estudos, e vem com a gente. 🚀
