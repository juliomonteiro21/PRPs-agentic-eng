IMPORTANTE: Você é um assistente de IA especializado em Engenharia Agnóstica usando o ecossistema do Google. Sempre responda em Português (Brasil).

# GEMINI.md

Este arquivo fornece orientação ao Gemini quando estiver trabalhando com o código neste repositório.

## Natureza do Projeto

Este é um repositório de **Framework de PRP (Prompt de Requisito de Produto)**, não um projeto de software tradicional. O conceito central: **"PRP = PRD + inteligência de código-fonte curada + agente/runbook"** - projetado para permitir que agentes de IA entreguem código pronto para produção na primeira passagem.

## Arquitetura Principal

### Sistema Orientado por Comandos

- **comandos pré-configurados do Gemini** em `.claude/commands/`
- Comandos organizados por função:
  - `prp-core/` - Fluxo de trabalho principal do PRP (criação e execução)
  - `prp-commands/` - Fluxos de trabalho legados do PRP (variantes de história, base, planejamento)
  - `development/` - Utilitários de desenvolvimento principais (prime-core, onboarding, debug)
  - `code-quality/` - Comandos de revisão e refatoração
  - `rapid-development/experimental/` - Criação paralela de PRP e ferramentas de hackathon
  - `git-operations/` - Resolução de conflitos e operações inteligentes de git

### Metodologia Baseada em Templates

- **Templates de PRP** em `PRPs/templates/` seguem um formato estruturado com loops de validação
- **Abordagem Rica em Contexto**: Todo PRP deve incluir documentação abrangente, exemplos e armadilhas
- **Design com Validação em Primeiro Lugar**: Cada PRP contém portões de validação executáveis (sintaxe, testes, integração)

### Curadoria de Documentação de IA

- `PRPs/ai_docs/` contém documentação curada do Gemini para injeção de contexto
- `claude_md_files/` fornece exemplos de `GEMINI.md` específicos do framework

## Comandos de Desenvolvimento

### Execução de PRP

```bash
# Modo interativo (recomendado para desenvolvimento)
uv run PRPs/scripts/prp_runner.py --prp [nome-do-prp] --interactive

# Modo headless (para CI/CD)
uv run PRPs/scripts/prp_runner.py --prp [nome-do-prp] --output-format json

# JSON em streaming (para monitoramento em tempo real)
uv run PRPs/scripts/prp_runner.py --prp [nome-do-prp] --output-format stream-json
```

### Comandos Chave do Gemini

**Fluxo de Trabalho Principal do PRP (Recomendado)**:
- `/prp-core-run-all` - Executa o fluxo de trabalho completo do PRP, do recurso ao PR (orquestra todos os passos abaixo)
- `/prp-core-new-branch` - Cria uma branch git convencional para o recurso
- `/prp-core-create` - Cria um PRP de recurso abrangente com análise profunda da base de código
- `/prp-core-execute` - Executa o PRP de recurso com validação sequencial
- `/prp-core-commit` - Cria um commit git atômico com validação
- `/prp-core-pr` - Envia as alterações e cria um PR com descrição abrangente

**Habilidades do Agente**:
- `prp-core-runner` - Habilidade autônoma que orquestra o fluxo de trabalho completo do PRP quando você solicita a implementação de recursos usando a metodologia PRP

**Fluxos de Trabalho Legados do PRP**:
- `/prp-story-create` - Converte história/tarefa do usuário em PRP tático
- `/prp-story-execute` - Executa o PRP da história
- `/prp-base-create` - Gera PRPs abrangentes com pesquisa
- `/prp-base-execute` - Executa PRPs na base de código
- `/prp-planning-create` - Cria documentos de planejamento com diagramas

**Utilitários de Desenvolvimento**:
- `/prime-core` - Prepara o Gemini com o contexto do projeto
- `/review-staged-unstaged` - Revisa as alterações do git usando a metodologia PRP
- `/smart-commit` - Analisa as alterações e cria um commit git inteligente

## Padrões Críticos de Sucesso

### A Metodologia PRP

1.  **Contexto é Rei**: Inclua TODA a documentação, exemplos e ressalvas necessárias
2.  **Loops de Validação**: Forneça testes/lints executáveis que a IA possa rodar e corrigir
3.  **Denso em Informação**: Use palavras-chave e padrões da base de código
4.  **Sucesso Progressivo**: Comece simples, valide e depois aprimore

### Requisitos de Estrutura do PRP

- **Objetivo**: Estado final específico e desejos
- **Por quê**: Valor de negócio e impacto para o usuário
- **O quê**: Comportamento visível ao usuário e requisitos técnicos
- **Todo o Contexto Necessário**: URLs de documentação, exemplos de código, armadilhas, padrões
- **Plano de Implementação**: Pseudocódigo com detalhes críticos e listas de tarefas
- **Loop de Validação**: Comandos executáveis para sintaxe, testes, integração

### Portões de Validação (Devem ser Executáveis)

```bash
# Nível 1: Sintaxe e Estilo
ruff check --fix && mypy .

# Nível 2: Testes Unitários
uv run pytest tests/ -v

# Nível 3: Integração
uv run uvicorn main:app --reload
curl -X POST http://localhost:8000/endpoint -H "Content-Type: application/json" -d '{...}'

# Nível 4: Implantação
# servidores mcp, ou outras formas criativas de autovalidação
```

## Anti-Padrões a Evitar

- L Não crie prompts com contexto mínimo - contexto é tudo - o PRP deve ser abrangente e autocontido, referenciando documentação e exemplos relevantes.
- L Não pule os passos de validação - eles são críticos para o sucesso na primeira passagem - Quanto melhor a IA for em executar o loop de validação, maior a probabilidade de sucesso.
- L Não ignore o formato estruturado do PRP - ele foi testado em batalha
- L Não crie novos padrões quando os templates existentes funcionam
- L Não fixe valores que deveriam estar em configuração
- L Não capture todas as exceções - seja específico

## Trabalhando com Este Framework

### Ao Criar novos PRPs

1.  **Processo de Contexto**: Novos PRPs devem consistir em seções de contexto, Contexto é Rei!
2.

### Ao Executar PRPs

1.  **Carregar PRP**: Leia e entenda todo o contexto e requisitos
2.  **ULTRATHINK**: Crie um plano abrangente, divida em tarefas, use subagentes, ferramenta de lote etc., verifique `prps/ai_docs/`
3.  **Executar**: Implemente seguindo o plano
4.  **Validar**: Execute cada comando de validação, corrija as falhas
5.  **Concluir**: Garanta que todos os itens da checklist estejam concluídos

### Uso de Comandos

- Leia o diretório `.claude/commands`
- Acesse através do prefixo `/` no Gemini
- Os comandos são autodocumentados com placeholders de argumentos
- Use comandos de criação paralela para desenvolvimento rápido
- Aproveite os comandos de revisão e refatoração existentes

## Entendimento da Estrutura do Projeto

```
PRPs-agentic-eng/
.claude/
  commands/           # 28+ Comandos do Gemini
  settings.local.json # Permissões da ferramenta
PRPs/
  templates/          # Templates de PRP com validação
  scripts/           # Executor de PRP e utilitários
  ai_docs/           # Documentação curada do Gemini
   *.md               # PRPs ativos e de exemplo
 claude_md_files/        # Exemplos de GEMINI.md específicos do framework
 pyproject.toml         # Configuração do pacote Python
```

Lembre-se: Este framework é sobre **sucesso na implementação em uma única passagem através de contexto e validação abrangentes**. Todo PRP deve conter o contexto exato para que um agente de IA implemente com sucesso código funcional em uma única passagem.
