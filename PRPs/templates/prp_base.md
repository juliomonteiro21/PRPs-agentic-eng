name: "Template Base de PRP v3 - Focado em Implementação com Padrões de Precisão"
description: |

---

## Objetivo

**Objetivo da Feature**: [Estado final específico e mensurável do que precisa ser construído]

**Entregável**: [Artefato concreto - endpoint de API, classe de serviço, integração, etc.]

**Definição de Sucesso**: [Como você saberá que isso está completo e funcionando]

## Persona do Usuário (se aplicável)

**Usuário Alvo**: [Tipo de usuário específico - desenvolvedor, usuário final, administrador, etc.]

**Caso de Uso**: [Cenário principal em que esta feature será usada]

**Jornada do Usuário**: [Fluxo passo a passo de como o usuário interage com esta feature]

**Pontos de Dor Abordados**: [Frustrações específicas do usuário que esta feature resolve]

## Por quê

- [Valor de negócio e impacto para o usuário]
- [Integração com features existentes]
- [Problemas que isso resolve e para quem]

## O quê

[Comportamento visível ao usuário e requisitos técnicos]

### Critérios de Aceite

- [ ] [Resultados mensuráveis específicos]

## Todo o Contexto Necessário

### Verificação de Completude do Contexto

_Antes de escrever este PRP, valide: "Se alguém não soubesse nada sobre esta base de código, teria tudo o que precisa para implementar isso com sucesso?"_

### Documentação e Referências

```yaml
# LEITURA OBRIGATÓRIA - Inclua estes na sua janela de contexto
- url: [URL completa com âncora de seção]
  why: [Métodos/conceitos específicos necessários para a implementação]
  critical: [Insights chave que previnem erros comuns de implementação]

- file: [caminho/exato/para/arquivo/de/padrao.py]
  why: [Padrão específico a ser seguido - estrutura de classe, tratamento de erros, etc.]
  pattern: [Breve descrição do padrão a ser extraído]
  gotcha: [Restrições ou limitações conhecidas a serem evitadas]

- docfile: [PRPs/ai_docs/dominio_especifico.md]
  why: [Documentação personalizada para padrões complexos de biblioteca/integração]
  section: [Seção específica se o documento for grande]
```

### Árvore da Base de Código Atual (rode `tree` na raiz do projeto) para obter uma visão geral da base de código

```bash

```

### Árvore da Base de Código Desejada com arquivos a serem adicionados e responsabilidade do arquivo

```bash

```

### Armadilhas Conhecidas da nossa base de código e Peculiaridades de Bibliotecas

```python
# CRÍTICO: [Nome da biblioteca] requer [configuração específica]
# Exemplo: FastAPI requer funções async para endpoints
# Exemplo: Este ORM não suporta inserções em lote acima de 1000 registros
```

## Plano de Implementação

### Modelos de dados e estrutura

Crie os modelos de dados principais, garantimos a segurança de tipos e a consistência.

```python
Exemplos:
 - modelos orm
 - modelos pydantic
 - esquemas pydantic
 - validadores pydantic

```

### Tarefas de Implementação (ordenadas por dependências)

```yaml
Tarefa 1: CRIAR src/models/{dominio}_models.py
  - IMPLEMENTAR: Modelos Pydantic {SpecificModel}Request, {SpecificModel}Response
  - SEGUIR padrão: src/models/existing_model.py (abordagem de validação de campo)
  - NOMEAÇÃO: CamelCase para classes, snake_case para campos
  - LOCALIZAÇÃO: Arquivo de modelo específico do domínio em src/models/

Tarefa 2: CRIAR src/services/{dominio}_service.py
  - IMPLEMENTAR: Classe {Domain}Service com métodos async
  - SEGUIR padrão: src/services/database_service.py (estrutura de serviço, tratamento de erros)
  - NOMEAÇÃO: Classe {Domain}Service, métodos async def create_*, get_*, update_*, delete_*
  - DEPENDÊNCIAS: Importar modelos da Tarefa 1
  - LOCALIZAÇÃO: Camada de serviço em src/services/

Tarefa 3: CRIAR src/tools/{acao}_{recurso}.py
  - IMPLEMENTAR: Wrapper de ferramenta MCP chamando métodos de serviço
  - SEGUIR padrão: src/tools/existing_tool.py (estrutura de ferramenta FastMCP)
  - NOMEAÇÃO: nome do arquivo em snake_case, nome da função da ferramenta descritivo
  - DEPENDÊNCIAS: Importar serviço da Tarefa 2
  - LOCALIZAÇÃO: Camada de ferramenta em src/tools/

Tarefa 4: MODIFICAR src/main.py ou src/server.py
  - INTEGRAR: Registrar nova ferramenta no servidor MCP
  - ENCONTRAR padrão: registros de ferramentas existentes
  - ADICIONAR: Importar e registrar nova ferramenta seguindo o padrão existente
  - PRESERVAR: Registros de ferramentas existentes e configuração do servidor

Tarefa 5: CRIAR src/services/tests/test_{dominio}_service.py
  - IMPLEMENTAR: Testes unitários para todos os métodos de serviço (caminho feliz, casos extremos, tratamento de erros)
  - SEGUIR padrão: src/services/tests/test_existing_service.py (uso de fixture, padrões de asserção)
  - NOMEAÇÃO: nomeação de função test_{metodo}_{cenario}
  - COBERTURA: Todos os métodos públicos com casos de teste positivos e negativos
  - LOCALIZAÇÃO: Testes ao lado do código que eles testam

Tarefa 6: CRIAR src/tools/tests/test_{acao}_{recurso}.py
  - IMPLEMENTAR: Testes unitários para a funcionalidade da ferramenta MCP
  - SEGUIR padrão: src/tools/tests/test_existing_tool.py (abordagem de teste de ferramenta MCP)
  - MOCK: Dependências de serviço externo
  - COBERTURA: Validação de entrada da ferramenta, respostas de sucesso, tratamento de erros
  - LOCALIZAÇÃO: Testes da ferramenta em src/tools/tests/
```

### Padrões de Implementação e Detalhes Chave

```python
# Mostre padrões críticos e armadilhas - seja conciso, foque em detalhes não óbvios

# Exemplo: Padrão de método de serviço
async def {dominio}_operation(self, request: {Domain}Request) -> {Domain}Response:
    # PADRÃO: Validação de entrada primeiro (siga src/services/existing_service.py)
    validated = self.validate_request(request)

    # ARMADILHA: [Restrição ou requisito específico da biblioteca]
    # PADRÃO: Abordagem de tratamento de erros (referencie o padrão de serviço existente)
    # CRÍTICO: [Requisito ou detalhe de configuração não óbvio]

    return {Domain}Response(status="success", data=result)

# Exemplo: Padrão de ferramenta MCP
@app.tool()
async def {nome_da_ferramenta}({parametros}) -> str:
    # PADRÃO: Validação da ferramenta e delegação de serviço (veja src/tools/existing_tool.py)
    # RETORNO: String JSON com formato de resposta padronizado
```

### Pontos de Integração

```yaml
BANCO DE DADOS:
  - migration: "Adicionar coluna 'feature_enabled' à tabela de usuários"
  - index: "CREATE INDEX idx_feature_lookup ON users(feature_id)"

CONFIG:
  - adicionar a: config/settings.py
  - pattern: "FEATURE_TIMEOUT = int(os.getenv('FEATURE_TIMEOUT', '30'))"

ROTAS:
  - adicionar a: src/api/routes.py
  - pattern: "router.include_router(feature_router, prefix='/feature')"
```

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

```bash
# Exemplos de Validação do Servidor MCP:

# Playwright MCP (para interfaces web)
playwright-mcp --url http://localhost:8000 --test-user-journey

# Docker MCP (para serviços em contêineres)
docker-mcp --build --test --cleanup

# Database MCP (para operações de dados)
database-mcp --validate-schema --test-queries --check-performance

# Validação de Lógica de Negócio Personalizada
# [Adicione comandos de validação específicos do domínio aqui]

# Teste de Desempenho (se houver requisitos de desempenho)
ab -n 100 -c 10 http://localhost:8000/{endpoint}

# Varredura de Segurança (se houver requisitos de segurança)
bandit -r src/

# Teste de Carga (se houver requisitos de escalabilidade)
# wrk -t12 -c400 -d30s http://localhost:8000/{endpoint}

# Validação da Documentação da API (se houver endpoints de API)
# swagger-codegen validate -i openapi.json

# Esperado: Todas as validações criativas passam, o desempenho atende aos requisitos
```

## Checklist de Validação Final

### Validação Técnica

- [ ] Todos os 4 níveis de validação concluídos com sucesso
- [ ] Todos os testes passam: `uv run pytest src/ -v`
- [ ] Sem erros de linting: `uv run ruff check src/`
- [ ] Sem erros de tipo: `uv run mypy src/`
- [ ] Sem problemas de formatação: `uv run ruff format src/ --check`

### Validação da Feature

- [ ] Todos os critérios de aceite da seção "O quê" foram atendidos
- [ ] Teste manual bem-sucedido: [comandos específicos do Nível 3]
- [ ] Casos de erro tratados graciosamente com mensagens de erro adequadas
- [ ] Pontos de integração funcionam conforme especificado
- [ ] Requisitos da persona do usuário satisfeitos (se aplicável)

### Validação da Qualidade do Código

- [ ] Segue os padrões e convenções de nomenclatura da base de código existente
- [ ] A localização dos arquivos corresponde à estrutura de árvore da base de código desejada
- [ ] Anti-padrões evitados (verifique na seção de Anti-Padrões)
- [ ] Dependências gerenciadas e importadas corretamente
- [ ] Alterações de configuração integradas corretamente

### Documentação e Implantação

- [ ] O código é autodocumentado com nomes claros de variáveis/funções
- [ ] Os logs são informativos, mas não verbosos
- [ ] Variáveis de ambiente documentadas se novas forem adicionadas

---

## Anti-Padrões a Evitar

- ❌ Não crie novos padrões quando os existentes funcionam
- ❌ Não pule a validação porque "deveria funcionar"
- ❌ Não ignore testes que falham - corrija-os
- ❌ Não use funções síncronas em um contexto assíncrono
- ❌ Não fixe valores que deveriam estar em configuração
- ❌ Não capture todas as exceções - seja específico
