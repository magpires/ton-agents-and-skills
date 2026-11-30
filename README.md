# 🧰 Acervo de Agents e Skills

Coleção pessoal de instruções e skills para tornar agentes de IA mais úteis no desenvolvimento de software. O acervo reúne orientações reutilizáveis para conduzir tarefas em repositórios e para revisar Pull Requests e Merge Requests.

> **Idioma:** os materiais deste repositório são escritos em português brasileiro (pt-BR).

## 📚 O que você encontra aqui

| Caminho | Para que serve |
| --- | --- |
| [`.agents/skills/ton-orchestrator-skills`](.agents/skills/ton-orchestrator-skills/SKILL.md) | Skill de entrada para contextualizar o repositório, ler instruções, selecionar skills e conduzir tarefas de desenvolvimento com segurança. |
| [`.agents/skills/ton-review-pr`](.agents/skills/ton-review-pr/SKILL.md) | Skill para revisar PRs e MRs, com critérios para projetos .NET e referências de apoio. |
| [`.agents/AGENTS-for-projects.md`](.agents/AGENTS-for-projects.md) | Instrução para adicionar a projetos que precisam orientar agentes sem uma pasta global de agents e skills. |

## 🚀 Como usar as skills

### Instalação no diretório global do usuário

Para manter as skills em um local único, independente da ferramenta de IA, use a pasta `~/.ai-global-agents-and-skills/skills/` no diretório do usuário. Em sistemas Windows, `~` representa a pasta do perfil do usuário; em macOS e Linux, representa a pasta pessoal.

Copie a pasta inteira de cada skill para preservar o `SKILL.md` e seus arquivos auxiliares. Por exemplo, `ton-review-pr` inclui referências usadas durante a revisão.

No Windows com PowerShell:

```powershell
$destino = Join-Path $HOME ".ai-global-agents-and-skills\skills"
New-Item -ItemType Directory -Force $destino
Copy-Item -Recurse .agents\skills\ton-orchestrator-skills $destino
Copy-Item -Recurse .agents\skills\ton-review-pr $destino
```

No macOS ou Linux:

```sh
destino="$HOME/.ai-global-agents-and-skills/skills"
mkdir -p "$destino"
cp -R .agents/skills/ton-orchestrator-skills .agents/skills/ton-review-pr "$destino/"
```

Se a ferramenta oferecer suporte a diretórios globais próprios, você também pode usar o diretório recomendado por ela. Depois, peça ao agente para usar a skill pelo nome, por exemplo: **“Use `ton-orchestrator-skills` para analisar este repositório.”**

### Em ferramentas sem uma pasta global

O arquivo `AGENTS-for-projects.md` foi criado para esse cenário. Ele orienta o agente a carregar o orquestrador e suas regras antes de trabalhar no projeto.

1. Instale a pasta `ton-orchestrator-skills` no diretório do usuário **`~/.ai-global-agents-and-skills/skills/ton-orchestrator-skills/`**, conforme os comandos acima. Assim, ferramentas diferentes podem usar a mesma cópia.
2. Copie [`AGENTS-for-projects.md`](.agents/AGENTS-for-projects.md) para a raiz do projeto em que você está trabalhando.
3. Renomeie a cópia para **`AGENTS.md`**.
4. Abra o projeto na ferramenta e solicite a tarefa normalmente. O agente deve ler o `AGENTS.md`, localizar o orquestrador no diretório do usuário e seguir as instruções aplicáveis.

Exemplo da estrutura no projeto de destino:

```text
meu-projeto/
├── AGENTS.md
└── (a skill fica no diretório do usuário)
```

No Antigravity ou em outra ferramenta sem diretório global de skills, confira se ela lê instruções `AGENTS.md` na raiz do projeto e se consegue acessar arquivos no diretório do usuário. O caminho do diretório pessoal varia por sistema operacional, mas `~` representa essa pasta nos exemplos e instruções.

> O `AGENTS-for-projects.md` é um modelo para ser copiado e renomeado no projeto de destino. Não é necessário renomeá-lo dentro deste acervo.

## 🧭 Skills disponíveis

### `ton-orchestrator-skills`

Use como ponto de partida para tarefas de desenvolvimento, análise, correção, documentação, testes e operações Git. A skill ajuda o agente a entender o projeto, consultar instruções relevantes, preservar o trabalho existente e respeitar os limites de autorização.

### `ton-review-pr`

Use para revisar Pull Requests ou Merge Requests, especialmente em projetos .NET. A skill contém critérios de revisão e arquivos de referência para aplicações WebAPI e Windows.

## ➕ Como adicionar uma nova skill

Crie uma pasta dentro de `.agents/skills/` com um `SKILL.md` que explique o objetivo, quando usar e o procedimento da skill. Inclua nessa pasta arquivos auxiliares necessários e atualize a tabela **O que você encontra aqui** para que a nova skill seja fácil de descobrir.

```text
.agents/
└── skills/
    └── minha-skill/
        ├── SKILL.md
        └── references/   # opcional
```

## 🗂️ Estrutura do repositório

```text
.
├── .agents/
│   ├── AGENTS-for-projects.md
│   └── skills/
│       ├── ton-orchestrator-skills/
│       │   └── SKILL.md
│       └── ton-review-pr/
│           ├── SKILL.md
│           └── references/
└── README.md
```

## 📄 Licença e uso

Este repositório é um acervo pessoal. Antes de redistribuir ou incorporar os materiais em outro contexto, confira a licença e as políticas aplicáveis ao projeto de destino.
