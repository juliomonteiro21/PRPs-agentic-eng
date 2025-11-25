---
name: "Template de PRP de História - Foco na Implementação de Tarefas"
description: "Template para converter histórias de usuário em tarefas de implementação executáveis"
---

## História Original

Cole a história original compartilhada pelo usuário abaixo:

```
[Descrição da história/tarefa do usuário do Jira/Linear/etc]
```

## Metadados da História

**Tipo de História**: [Feature/Bug/Melhoria/Refatoração]
**Complexidade Estimada**: [Baixa/Média/Alta]
**Sistemas Primários Afetados**: [Lista dos principais componentes/serviços]

---

## REFERÊNCIAS DE CONTEXTO

[Documentação e padrões descobertos automaticamente]

- {caminho_do_arquivo} - {Por que este padrão/arquivo é relevante}
- {caminho_do_doc} - {Seções específicas necessárias para a implementação}
- {url_externa} - {Documentação da biblioteca ou exemplos}

---

## TAREFAS DE IMPLEMENTAÇÃO

[Blocos de tarefas em ordem de dependência - cada bloco é atômico e testável]

### Conceito Para Tarefas

- Estamos usando palavras-chave densas em informação para sermos específicos e concisos sobre os passos e detalhes da implementação.
- As tarefas devem ser detalhadas e específicas para garantir clareza e precisão.
- O desenvolvedor que executará as tarefas deve ser capaz de completar a tarefa usando apenas o contexto deste arquivo, com referências a caminhos relevantes da base de código e pontos de integração.

### {AÇÃO} {arquivo_alvo}:

- {VERBO/PALAVRA-CHAVE}: {Detalhe específico da implementação}
- {PADRÃO}: {Padrão existente a ser seguido da base de código}
- {IMPORTS}: {Imports ou dependências necessárias}
- {ARMADILHA}: {Problemas conhecidos ou restrições a serem evitadas}
- **VALIDAR**: `{comando de validação executável}`

### Exemplo de Formato:

### CRIAR services/user_service.py:

- IMPLEMENTAR: Classe UserService com operações CRUD assíncronas
- PADRÃO: Seguir a estrutura de services/product_service.py
- IMPORTS: from models.user import User; from db import get_session
- ARMADILHA: Sempre use o gerenciador de contexto de sessão assíncrono
- **VALIDAR**: ` uv run python -c "from services.user_service import UserService; print('✓ Importação bem-sucedida')"`

### ATUALIZAR api/routes.py:

- ADICIONAR: user_router ao roteador principal
- ENCONTRAR: `app.include_router(product_router)`
- INSERIR: `app.include_router(user_router, prefix="/users", tags=["users"])`
- **VALIDAR**: `grep -q "user_router" api/routes.py && echo "✓ Roteador adicionado"`

### ADICIONAR tests/

- CRIAR: tests/user_service_test.py
- IMPLEMENTAR: Casos de teste para a classe UserService
- PADRÃO: Seguir a estrutura de tests/product_service_test.py
- IMPORTS: from services.user_service import UserService; from models.user import User; from db import get_session
- ARMADILHA: Use o gerenciador de contexto de sessão assíncrono nos testes
- **VALIDAR**: `uv run python -m pytest tests/user_service_test.py && echo "✓ Testes passaram"`

---

## Loop de Validação

### Nível 1: Sintaxe e Estilo (Feedback Imediato)

```bash
# Rode após a criação de cada arquivo - corrija antes de prosseguir
ruff check src/{novos_arquivos} --fix     # Formata automaticamente e corrige problemas de linting
mypy src/{novos_arquivos}                 # Verificação de tipos com arquivos específicos
ruff format src/{novos_arquivos}          # Garante formatação consistente

# Validação em todo o projeto
ruff check src/ --fix
mypy src/
ruff format src/

# Esperado: Zero erros. Se existirem erros, LEIA a saída e corrija antes de prosseguir.
```

### Nível 2: Testes Unitários (Validação de Componentes)

```bash
# Teste cada componente conforme ele é criado
uv run pytest src/services/tests/test_{dominio}_service.py -v
uv run pytest src/tools/tests/test_{acao}_{recurso}.py -v

# Suíte de testes completa para as áreas afetadas
uv run pytest src/services/tests/ -v
uv run pytest src/tools/tests/ -v

# Validação de cobertura (se ferramentas de cobertura estiverem disponíveis)
uv run pytest src/ --cov=src --cov-report=term-missing

# Esperado: Todos os testes passam. Se falhar, depure a causa raiz e corrija a implementação.
```

### Nível 3: Teste de Integração (Validação do Sistema)

```bash
# Validação de inicialização do serviço
uv run python main.py &
sleep 3  # Permite tempo de inicialização

# Validação de verificação de saúde
curl -f http://localhost:8000/health || echo "Falha na verificação de saúde do serviço"

# Teste de endpoint específico da feature
curl -X POST http://localhost:8000/{seu_endpoint} \
  -H "Content-Type: application/json" \
  -d '{"test": "data"}' \
  | jq .  # Imprime a resposta JSON formatada

# Validação do servidor MCP (se baseado em MCP)
# Teste a funcionalidade da ferramenta MCP
echo '{"method": "tools/call", "params": {"name": "{nome_da_ferramenta}", "arguments": {}}}' | \
  uv run python -m src.main

# Validação do banco de dados (se houver integração com banco de dados)
# Verifique o esquema do banco de dados, conexões, migrações
psql $DATABASE_URL -c "SELECT 1;" || echo "Falha na conexão com o banco de dados"

# Esperado: Todas as integrações funcionando, respostas adequadas, sem erros de conexão
```

### Nível 4: Validação Criativa e Específica do Domínio

Você pode usar CLIs que estão instaladas no sistema ou servidores MCP para estender a validação e o ciclo de auto-fechamento.

Identifique se você está conectado a algum servidor MCP que pode ser usado para validação e se você tem alguma ferramenta CLI instalada no sistema que pode ajudar na validação.

Por exemplo:

```bash
# Exemplos de Validação do Servidor MCP:

# Playwright MCP (para interfaces web)
playwright-mcp --url http://localhost:8000 --test-user-journey

# Docker MCP (para serviços em contêineres)
docker-mcp --build --test --cleanup

# Database MCP (para operações de dados)
database-mcp --validate-schema --test-queries --check-performance
```

---

## CHECKLIST DE CONCLUSÃO

- [ ] Todas as tarefas concluídas
- [ ] A validação de cada tarefa passou
- [ ] A suíte de testes completa passa
- [ ] Sem erros de linting
- [ ] Todos os portões de validação disponíveis passaram
- [ ] Os critérios de aceite da história foram atendidos

---

## Notas

[Qualquer contexto adicional, decisões tomadas ou itens de acompanhamento]

```

```
