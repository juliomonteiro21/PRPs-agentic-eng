---
Destinado a tarefas do Jira/GitHub ou outros sistemas de gerenciamento de tarefas para detalhar e planejar a implementação.
---

# Template de Tarefa v2 - Denso em Informação com Loops de Validação

> Tarefas concisas e executáveis com contexto embutido e comandos de validação

## Formato

```
[AÇÃO] caminho/para/o/arquivo:
  - [OPERAÇÃO]: [DETALHES]
  - VALIDAR: [COMANDO]
  - SE_FALHAR: [DICA_DE_DEBUG]
```

## Palavras-chave de Ações a serem usadas ao criar tarefas para descrições concisas e significativas

- **LER**: Entender padrões existentes
- **CRIAR**: Novo arquivo com conteúdo específico
- **ATUALIZAR**: Modificar arquivo existente
- **DELETAR**: Remover arquivo/código
- **ENCONTRAR**: Procurar por padrões
- **TESTAR**: Verificar comportamento
- **CORRIGIR**: Depurar e reparar

## Seção de Contexto Crítico

```yaml
# Inclua estes ANTES das tarefas quando o contexto for crucial
contexto:
  docs:
    - url: [Documentação da API]
      foco: [método/seção específico]

  padroes:
    - arquivo: existente/exemplo.py
      copiar: [nome do padrão]

  armadilhas:
    - problema: "A Biblioteca X requer Y"
      correcao: "Sempre faça Z primeiro"
```

## Exemplos de Tarefas com Validação

### Tarefas de Configuração

```
LER src/config/settings.py:
  - ENTENDER: Estrutura de configuração atual
  - ENCONTRAR: Padrão de configuração do modelo
  - NOTAR: A configuração usa pydantic BaseSettings

LER tests/test_models.py:
  - ENTENDER: Padrão de teste para modelos
  - ENCONTRAR: Abordagem de configuração de fixtures
  - NOTAR: Usa pytest-asyncio para testes assíncronos
```

### Tarefas de Implementação

````
ATUALIZAR caminho/para/o/arquivo:
  - ENCONTRAR: MODEL_REGISTRY = {
  - ADICIONAR: "novo-modelo": NovaClasseModelo,
  - VALIDAR: python -c "from caminho/para/o/arquivo import MODEL_REGISTRY; assert 'novo-modelo' in MODEL_REGISTRY"
  - SE_FALHAR: Verifique a declaração de importação para NovaClasseModelo

CRIAR caminho/para/o/arquivo:
  - COPIAR_PADRÃO: caminho/para/outro/arquivo
  - IMPLEMENTAR:
   - [Descrição detalhada do que precisa ser implementado com base na inteligência da base de código]
  - VALIDAR: uv run pytest caminho/para/o/arquivo -v

ATUALIZAR caminho/para/o/arquivo:
  - ENCONTRAR: app.include_router(
  - ADICIONAR_DEPOIS:
    ```python
    from .endpoints import novo_modelo_router
    app.include_router(novo_modelo_router, prefix="/api/v1")
    ```
  - VALIDAR: uv run pytest caminho/para/o/arquivo -v
````

## Pontos de Verificação de Validação

```
CHECKPOINT sintaxe:
  - RODAR: ruff check && mypy .
  - CORRIGIR: Quaisquer problemas relatados
  - CONTINUAR: Apenas quando estiver limpo

CHECKPOINT testes:
  - RODAR: uv run pytest caminho/para/o/arquivo -v
  - EXIGIR: Todos passando
  - DEBUGAR: uv run pytest -vvs caminho/para/o/arquivo/teste_com_falha.py
  - CONTINUAR: Apenas quando tudo estiver verde

CHECKPOINT integração:
  - INICIAR: docker-compose up -d
  - RODAR: ./scripts/teste_integracao.sh
  - ESPERAR: "Todos os testes passaram"
  - LIMPAR: docker-compose down
```

## Padrões de Depuração

```
DEBUGAR erro_de_importacao:
  - VERIFICAR: O arquivo existe no caminho
  - VERIFICAR: __init__.py em todos os diretórios pais
  - TENTAR: python -c "import caminho/para/o/arquivo"
  - CORRIGIR: Adicionar ao PYTHONPATH ou corrigir a importação

DEBUGAR falha_de_teste:
  - RODAR: uv run pytest -vvs caminho/para/o/teste.py::nome_do_teste
  - ADICIONAR: print(f"Debug: {variavel}")
  - IDENTIFICAR: Problema de asserção vs implementação
  - CORRIGIR: Atualizar o teste ou corrigir o código

DEBUGAR erro_de_api:
  - VERIFICAR: O servidor está rodando (ps aux | grep uvicorn)
  - TESTAR: curl http://localhost:8000/health
  - LER: Logs do servidor para o stack trace
  - CORRIGIR: Com base no erro específico
```

## Exemplos de Tarefas Comuns

### Adicionar Nova Feature

```
1. LER feature similar existente
2. CRIAR novo arquivo da feature (COPIAR padrão)
3. ATUALIZAR registro/roteador para incluir
4. CRIAR testes para a feature
5. TESTAR todos os testes passam
6. CORRIGIR quaisquer problemas de linting/tipagem
7. TESTAR a integração funciona
```

### Corrigir Bug

```
1. CRIAR teste que falha e reproduz o bug
2. TESTAR e confirmar que o teste falha
3. LER o código relevante para entender
4. ATUALIZAR o código com a correção
5. TESTAR e confirmar que o teste agora passa
6. TESTAR que nenhum outro teste quebrou
7. ATUALIZAR o changelog
```

### Refatorar Código

```
1. TESTAR que os testes atuais passam (linha de base)
2. CRIAR nova estrutura (não deletar a antiga ainda)
3. ATUALIZAR um uso para a nova estrutura
4. TESTAR que ainda passa
5. ATUALIZAR os usos restantes incrementalmente
6. DELETAR a estrutura antiga
7. TESTAR que a suíte completa de testes passa
```

## Dicas para Tarefas Eficazes

- Use VALIDAR após cada mudança
- Inclua dicas de SE_FALHAR para problemas comuns
- Referencie números de linha ou padrões específicos
- Mantenha os comandos de validação simples e rápidos
- Encadear tarefas relacionadas com dependências claras
- Sempre inclua passos de rollback/desfazer para mudanças arriscadas
