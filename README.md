# PRP (Prompts de Requisito de Produto)

- Uma coleção de prompts que uso no meu trabalho diário

## Passo a passo em Vídeo

👉 https://www.youtube.com/watch?v=KVOZ9s1S9Gk&lc=UgzfwxvFjo6pKEyPo1R4AaABAg

### ☕ Apoie Este Trabalho

**Encontrou valor nestes recursos?**

👉 **Pague-me um café:** https://coff.ee/wirasm

Dediquei um tempo considerável para criar estes recursos e prompts. Se você encontrar valor neste projeto, por favor, considere me pagar um café para apoiar meu trabalho.

Isso me ajudará a manter e melhorar os recursos disponíveis gratuitamente

---

### 🎯 Transforme Sua Equipe com Workshops de Engenharia de IA

**Pronto para ir além de demos de brinquedo para sistemas de IA prontos para produção?**

👉 **Agende um workshop:** https://www.rasmuswiding.com/

✅ **O que você receberá:**

- Coloque sua equipe no caminho para se tornarem usuários avançados de IA
- Aprenda a metodologia PRP exata usada pelas principais equipes de engenharia
- Treinamento prático com Claude Code, PRPs e bases de código reais
- De workshops de engenharia de IA para iniciantes a avançados para equipes e indivíduos

💡 **Perfeito para:** Equipes de engenharia, equipes de produto e desenvolvedores que desejam uma IA que realmente funcione em produção

Vamos conversar!
Contate-me diretamente em rasmus@widinglabs.com

# Recursos de Engenharia de IA para Claude Code

Uma biblioteca abrangente de ativos e engenharia de contexto para Engenharia Agnóstica, otimizada para Claude Code. Este repositório fornece a metodologia de Prompt de Requisito de Produto (PRP), comandos pré-configurados e extensa documentação para permitir o desenvolvimento assistido por IA que entrega código pronto para produção na primeira passagem.

## O que é PRP?

Prompt de Requisito de Produto (PRP)

## Em resumo

Um PRP é um PRD + inteligência de código-fonte curada + agente/runbook — o pacote mínimo viável que uma IA precisa para, de forma plausível, entregar código pronto para produção na primeira passagem.

O Prompt de Requisito de Produto (PRP) é uma metodologia de prompt estruturada estabelecida pela primeira vez no verão de 2024 com a engenharia de contexto em seu cerne. Um PRP fornece a um agente de codificação de IA tudo o que ele precisa para entregar uma fatia vertical de software funcional — nem mais, nem menos.

### Como o PRP se Difere do PRD Tradicional

Um PRD tradicional esclarece o que o produto deve fazer e por que os clientes precisam dele, mas evita deliberadamente como ele será construído.

Um PRP mantém as seções de objetivo e justificativa de um PRD, mas adiciona três camadas críticas para a IA:

### Contexto

Caminhos e conteúdos de arquivos precisos, versões de bibliotecas e contexto de bibliotecas, exemplos de trechos de código. LLMs geram código de maior qualidade quando recebem referências diretas no prompt em vez de descrições amplas. Uso de um diretório `ai_docs/` para injetar documentação de bibliotecas e outros documentos.

## Começando

### Opção 1: Copiar Recursos para o Seu Projeto Existente

1.  **Copie os comandos do Claude** para o seu projeto:

    ```bash
    # Da raiz do seu projeto
    cp -r /path/to/PRPs-agentic-eng/.claude/commands .claude/
    ```

2.  **Copie os templates e o executor do PRP**:

    ```bash
    cp -r /path/to/PRPs-agentic-eng/PRPs/templates PRPs/
    cp -r /path/to/PRPs-agentic-eng/PRPs/scripts PRPs/
    cp /path/to/PRPs-agentic-eng/PRPs/README.md PRPs/
    ```

3.  **Copie a documentação da IA** (opcional, mas recomendado):
    ```bash
    cp -r /path/to/PRPs-agentic-eng/PRPs/ai_docs PRPs/
    ```

### Opção 2: Clonar e Iniciar um Novo Projeto

1.  **Clone este repositório**:

    ```bash
    git clone https://github.com/Wirasm/PRPs-agentic-eng.git
    cd PRPs-agentic-eng
    ```

2.  **Crie a estrutura do seu projeto**:

    ```bash
    # Exemplo para um projeto Python
    mkdir -p src/tests
    touch src/__init__.py
    touch pyproject.toml
    touch CLAUDE.md
    ```

3.  **Inicialize com UV** (para projetos Python):
    ```bash
    uv venv
    uv sync
    ```

## Usando Comandos do Claude

O diretório `.claude/commands/` contém 12 comandos pré-configurados que aparecem como comandos de barra no Claude Code.

### Comandos Disponíveis

1.  **Criação e Execução de PRP**:
    *   `/create-base-prp` - Gera PRPs abrangentes com pesquisa
    *   `/execute-base-prp` - Executa PRPs na base de código
    *   `/planning-create` - Cria documentos de planejamento com diagramas
    *   `/spec-create-adv` - Criação avançada de especificações
    *   `/spec-execute` - Executa especificações

2.  **Revisão e Refatoração de Código**:
    *   `/review-general` - Revisão geral de código
    *   `/review-staged-unstaged` - Revisa alterações do git
    *   `/refactor-simple` - Tarefas simples de refatoração

3.  **Git & GitHub**:
    *   `/create-pr` - Cria pull requests

4.  **Utilitários**:
    *   `/prime-core` - Prepara o Claude com o contexto do projeto
    *   `/onboarding` - Processo de integração para novos membros da equipe
    *   `/debug` - Fluxo de trabalho de depuração

### Como Usar Comandos

1.  **No Claude Code**, digite `/` para ver os comandos disponíveis
2.  **Selecione um comando** e forneça os argumentos quando solicitado
3.  **Exemplo de uso**:
    ```
    /create-base-prp sistema de autenticação de usuário com OAuth2
    ```

## Usando PRPs

### Criando um PRP

1.  **Use o template** como ponto de partida:

    ```bash
    cp PRPs/templates/prp_base.md PRPs/my-feature.md
    ```

2.  **Preencha as seções**:
    *   Objetivo: O que precisa ser construído
    *   Por quê: Valor de negócio e impacto para o usuário
    *   Contexto: Documentação, exemplos de código, armadilhas
    *   Plano de Implementação: Tarefas e pseudocódigo
    *   Loop de Validação: Testes executáveis

3.  **Ou use o Claude para gerar um**:
    ```
    /create-base-prp implementar autenticação de usuário com tokens JWT
    ```

### Executando um PRP

1.  **Usando o script executor**:

    ```bash
    # Modo interativo (recomendado para desenvolvimento)
    uv run PRPs/scripts/prp_runner.py --prp my-feature --interactive

    # Modo headless (para CI/CD)
    uv run PRPs/scripts/prp_runner.py --prp my-feature --output-format json

    # JSON em streaming (para monitoramento em tempo real)
    uv run PRPs/scripts/prp_runner.py --prp my-feature --output-format stream-json
    ```

2.  **Usando comandos do Claude**:
    ```
    /execute-base-prp PRPs/my-feature.md
    ```

### Melhores Práticas de PRP

1.  **Contexto é Rei**: Inclua TODA a documentação, exemplos e ressalvas necessárias
2.  **Loops de Validação**: Forneça testes/lints executáveis que a IA possa rodar e corrigir
3.  **Denso em Informação**: Use palavras-chave e padrões da base de código
4.  **Sucesso Progressivo**: Comece simples, valide e depois aprimore

### Exemplo de Estrutura de PRP

```markdown
## Objetivo

Implementar autenticação de usuário com tokens JWT

## Por quê

- Habilitar sessões de usuário seguras
- Suportar autenticação de API
- Substituir a autenticação básica pelo padrão da indústria

## O quê

Sistema de autenticação baseado em JWT com login, logout e atualização de token

### Critérios de Aceite

- [ ] Usuários podem fazer login com e-mail/senha
- [ ] Tokens JWT expiram após 24 horas
- [ ] Tokens de atualização funcionam corretamente
- [ ] Todos os endpoints devidamente protegidos

## Todo o Contexto Necessário

### Documentação e Referências

- url: https://jwt.io/introduction/
  why: Estrutura e melhores práticas de JWT

- file: src/auth/basic_auth.py
  why: Padrão de autenticação atual a ser substituído

- doc: https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/
  section: OAuth2 com Senha e JWT

### Armadilhas Conhecidas

# CRÍTICO: Use o algoritmo RS256 para produção

# CRÍTICO: Armazene os tokens de atualização em cookies httpOnly

# CRÍTICO: Implemente uma blacklist de tokens para logout

## Plano de Implementação

[... plano de implementação detalhado ...]

## Loop de Validação

### Nível 1: Sintaxe e Estilo

ruff check src/ --fix
mypy src/

### Nível 2: Testes Unitários

uv run pytest tests/test_auth.py -v

### Nível 3: Teste de Integração

curl -X POST http://localhost:8000/auth/login \
 -H "Content-Type: application/json" \
 -d '{"email": "test@example.com", "password": "testpass"}'
```

## Recomendações de Estrutura do Projeto

```
seu-projeto/
|-- .claude/
|   |-- commands/          # Comandos do Claude Code
|   `-- settings.json      # Permissões da ferramenta
|-- PRPs/
|   |-- templates/         # Templates de PRP
|   |-- scrips/           # Executor de PRP
|   |-- ai_docs/          # Documentação da biblioteca
|   |-- completed/        # PRPs concluídos
|   `-- *.md              # PRPs ativos
|-- CLAUDE.md             # Diretrizes específicas do projeto
|-- src/                  # Seu código-fonte
`-- tests/                # Seus testes
```

## Configurando o CLAUDE.md

Crie um arquivo `CLAUDE.md` na raiz do seu projeto com:

1.  **Princípios Fundamentais**: KISS, YAGNI, etc.
2.  **Estrutura do Código**: Limites de tamanho de arquivo, comprimento da função
3.  **Arquitetura**: Como seu projeto está organizado
4.  **Testes**: Padrões e requisitos de teste
5.  **Convenções de Estilo**: Diretrizes específicas da linguagem
6.  **Comandos de Desenvolvimento**: Como rodar testes, lint, etc.

Veja o exemplo de CLAUDE.md neste repositório para um template abrangente.

## Uso Avançado

### Executando Múltiplas Sessões do Claude

Use Git worktrees para desenvolvimento paralelo:

```bash
git worktree add -b feature-auth ../project-auth
git worktree add -b feature-api ../project-api

# Execute o Claude em cada worktree
cd ../project-auth && claude
cd ../project-api && claude
```

### Integração CI/CD

Use o executor de PRP no modo headless:

```yaml
# Exemplo de GitHub Actions
- name: Execute PRP
  run: |
    uv run PRPs/scripts/prp_runner.py \
      --prp implement-feature \
      --output-format json > result.json
```

### Comandos Personalizados

Crie seus próprios comandos em `.claude/commands/`:

```markdown
# .claude/commands/my-command.md

# Meu Comando Personalizado

Faça algo específico para o meu projeto.

## Argumentos: $ARGUMENTS

[Sua implementação de comando]
```

## Recursos Incluídos

### Documentação (PRPs/ai_docs/)

- `cc_base.md` - Documentação principal do Claude Code
- `cc_actions_sdk.md` - Integração com GitHub Actions e SDK
- `cc_best_practices.md` - Guia de melhores práticas
- `cc_settings.md` - Configuração e segurança
- `cc_tutorials.md` - Tutoriais passo a passo

### Templates (PRPs/templates/)

- `prp_base.md` - Template de PRP abrangente com validação
- `prp_spec.md` - Template de especificação
- `prp_planning_base.md` - Template de planejamento com diagramas

### Exemplo de PRP

- `example-from-workshop-mcp-crawl4ai-refactor-1.md` - Exemplo de refatoração do mundo real

## Licença

Licença MIT

## Suporte

Dediquei um tempo considerável para criar estes recursos e prompts. Se você encontrar valor neste projeto, por favor, considere me pagar um café para apoiar meu trabalho.

👉 **Pague-me um café:** https://coff.ee/wirasm

---

Lembre-se: O objetivo é o sucesso da implementação em uma única passagem através de um contexto abrangente. Feliz codificação com o Claude Code!
