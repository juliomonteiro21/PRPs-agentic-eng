name: "Template TypeScript de PRP v3 - Focado em Implementação com Padrões de Precisão"
description: |

---

## Objetivo

**Objetivo da Feature**: [Estado final específico e mensurável do que precisa ser construído]

**Entregável**: [Artefato concreto - componente React, rota de API, integração, etc.]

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

- file: [caminho/exato/para/arquivo/de/padrao.tsx]
  why: [Padrão específico a ser seguido - estrutura de componente, uso de hook, etc.]
  pattern: [Breve descrição do padrão a ser extraído]
  gotcha: [Restrições ou limitações conhecidas a serem evitadas]

- docfile: [PRPs/ai_docs/typescript_especifico.md]
  why: [Documentação personalizada para padrões complexos de TypeScript/Next.js]
  section: [Seção específica se o documento for grande]
```

### Árvore da Base de Código Atual (rode `tree` na raiz do projeto) para obter uma visão geral da base de código

```bash

```

### Árvore da Base de Código Desejada com arquivos a serem adicionados e responsabilidade do arquivo

```bash

```

### Armadilhas Conhecidas da nossa base de código e Peculiaridades de Bibliotecas

```typescript
// CRÍTICO: [Nome da biblioteca] requer [configuração específica]
// Exemplo: Next.js 15 App Router - Manipuladores de rota devem exportar funções nomeadas
// Exemplo: a diretiva 'use client' deve estar no topo do arquivo e afeta toda a árvore de componentes
// Exemplo: Componentes de Servidor não podem usar APIs de navegador ou manipuladores de eventos
// Exemplo: Usamos o modo estrito do TypeScript e exigimos tipagem adequada
```

## Plano de Implementação

### Modelos de dados e estrutura

Crie os modelos de dados principais, garantimos a segurança de tipos e a consistência.

```typescript
Exemplos:
 - Esquemas Zod para validação
 - Interfaces/tipos TypeScript
 - Tipos de esquema de banco de dados
 - Tipos de resposta de API
 - Tipos de props de componente

```

### Tarefas de Implementação (ordenadas por dependências)

```yaml
Tarefa 1: CRIAR lib/types/{dominio}.types.ts
  - IMPLEMENTAR: Interfaces e tipos TypeScript para modelos de domínio
  - SEGUIR padrão: lib/types/existing.types.ts (estrutura de interface, padrões de exportação)
  - NOMEAÇÃO: PascalCase para interfaces, camelCase para propriedades
  - LOCALIZAÇÃO: Definições de tipo em lib/types/

Tarefa 2: CRIAR components/{dominio}/{ComponentName}.tsx
  - IMPLEMENTAR: Componente React com interface de props TypeScript adequada
  - SEGUIR padrão: components/existing/ExistingComponent.tsx (estrutura de componente, tipagem de props)
  - NOMEAÇÃO: PascalCase para componentes, camelCase para props, kebab-case para classes CSS
  - DEPENDÊNCIAS: Importar tipos da Tarefa 1
  - LOCALIZAÇÃO: Camada de componente em components/{dominio}/

Tarefa 3: CRIAR app/api/{recurso}/route.ts
  - IMPLEMENTAR: Manipuladores de rota de API do Next.js (GET, POST, etc.)
  - SEGUIR padrão: app/api/existing/route.ts (manipulação de requisição/resposta, padrões de erro)
  - NOMEAÇÃO: Exportações nomeadas (GET, POST, PUT, DELETE), tipagem TypeScript adequada
  - DEPENDÊNCIAS: Importar tipos e componentes das tarefas anteriores
  - LOCALIZAÇÃO: Rotas de API em app/api/{recurso}/

Tarefa 4: CRIAR app/{feature}/page.tsx
  - IMPLEMENTAR: Componente de página Next.js usando componentes de domínio
  - SEGUIR padrão: app/existing-page/page.tsx (estrutura de página, metadados, limites de erro)
  - NOMEAÇÃO: Exportação padrão, exportação de metadados adequada, props de página TypeScript
  - DEPENDÊNCIAS: Importar componentes da Tarefa 2, tipos da Tarefa 1
  - LOCALIZAÇÃO: Rotas de página em app/{feature}/

Tarefa 5: CRIAR hooks/use{DomainAction}.ts
  - IMPLEMENTAR: Hooks React personalizados para gerenciamento de estado e chamadas de API
  - SEGUIR padrão: hooks/useExisting.ts (estrutura de hook, genéricos TypeScript, tratamento de erros)
  - NOMEAÇÃO: use{ActionName} com tipos de retorno TypeScript adequados
  - DEPENDÊNCIAS: Importar tipos da Tarefa 1, endpoints de API da Tarefa 3
  - LOCALIZAÇÃO: Hooks personalizados em hooks/

Tarefa 6: CRIAR __tests__/{component}.test.tsx
  - IMPLEMENTAR: Testes Jest/Testing Library para componentes e hooks
  - SEGUIR padrão: __tests__/existing.test.tsx (estrutura de teste, padrões de mock)
  - NOMEAÇÃO: Blocos `describe`, convenções de nomenclatura de testes, tipagem de teste TypeScript
  - COBERTURA: Todos os componentes e hooks com casos de teste positivos e negativos
  - LOCALIZAÇÃO: Testes ao lado do código que eles testam
```

### Padrões de Implementação e Detalhes Chave

```typescript
// Mostre padrões críticos e armadilhas - seja conciso, foque em detalhes não óbvios

// Exemplo: Padrão de componente
interface {Domain}Props {
  // PADRÃO: Interfaces TypeScript estritas (siga lib/types/existing.types.ts)
  data: {Domain}Data;
  onAction?: (id: string) => void;
}

export function {Domain}Component({ data, onAction }: {Domain}Props) {
  // PADRÃO: Padrões de componente Cliente/Servidor (verifique componentes existentes)
  // ARMADILHA: 'use client' é necessário para manipuladores de eventos, useState, useEffect
  // CRÍTICO: Componentes de Servidor para busca de dados, Componentes de Cliente para interatividade

  return (
    // PADRÃO: Abordagem de estilização consistente (veja components/ui/)
    <div className="existing-class-pattern">
      {/* Siga os padrões de composição de componentes existentes */}
    </div>
  );
}

// Exemplo: Padrão de rota de API
export async function GET(request: Request): Promise<Response> {
  // PADRÃO: Validação de requisição e tratamento de erros (veja app/api/existing/route.ts)
  // ARMADILHA: [Restrição específica de TypeScript ou requisito do Next.js]
  // RETORNO: Objeto de resposta com tipagem TypeScript adequada
}

// Exemplo: Padrão de hook personalizado
export function use{Domain}Action(): {Domain}ActionResult {
  // PADRÃO: Estrutura de hook com genéricos TypeScript (veja hooks/useExisting.ts)
  // ARMADILHA: [Regras de hooks do React e requisitos de tipagem do TypeScript]
}
```

### Pontos de Integração

```yaml
BANCO DE DADOS:
  - migration: "Adicionar tabela 'feature_data' com índices adequados"
  - client: "@/lib/database/client"
  - pattern: "createClient() para componentes de cliente, createServerClient() para componentes de servidor"

CONFIG:
  - adicionar a: .env.local
  - pattern: "NEXT_PUBLIC_* para variáveis de ambiente do lado do cliente"
  - pattern: "FEATURE_TIMEOUT = process.env.FEATURE_TIMEOUT || '30000'"

ROTAS:
  - estrutura de arquivo: app/feature-name/page.tsx
  - rotas de api: app/api/feature-name/route.ts
  - middleware: middleware.ts (nível raiz)
```

## Loop de Validação

### Nível 1: Sintaxe e Estilo (Feedback Imediato)

```bash
# Rode após a criação de cada arquivo - corrija antes de prosseguir
npm run lint                    # Verificações do ESLint com regras TypeScript
npx tsc --noEmit               # Verificação de tipos TypeScript (sem saída JS)
npm run format                 # Formatação com Prettier

# Validação em todo o projeto
npm run lint:fix               # Corrige automaticamente problemas de linting
npm run type-check             # Validação completa do TypeScript

# Esperado: Zero erros. Se existirem erros, LEIA a saída e corrija antes de prosseguir.
```

### Nível 2: Testes Unitários (Validação de Componentes)

```bash
# Teste cada componente/hook conforme ele é criado
npm test -- __tests__/{domain}.test.tsx
npm test -- __tests__/use{Hook}.test.ts

# Suíte de testes completa para as áreas afetadas
npm test -- components/{domain}/
npm test -- hooks/

# Validação de cobertura (se disponível)
npm test -- --coverage --watchAll=false

# Esperado: Todos os testes passam. Se falhar, depure a causa raiz e corrija a implementação.
```

### Nível 3: Teste de Integração (Validação do Sistema)

```bash
# Validação do servidor de desenvolvimento
npm run dev &
sleep 5  # Permite tempo de inicialização do Next.js

# Validação de carregamento de página
curl -I http://localhost:3000/{feature-page}
# Esperado: resposta 200 OK

# Validação de endpoint de API
curl -X POST http://localhost:3000/api/{resource} \
  -H "Content-Type: application/json" \
  -d '{"test": "data"}' \
  | jq .  # Imprime a resposta JSON formatada

# Validação de build de produção
npm run build
# Esperado: Build bem-sucedido sem erros ou avisos do TypeScript

# Validação de renderização de componente (se SSR/SSG)
curl http://localhost:3000/{page} | grep -q "conteudo-esperado"

# Esperado: Todas as integrações funcionando, respostas adequadas, sem erros de hidratação
```

### Nível 4: Validação Criativa e Específica do Domínio

```bash
# Validação Específica de TypeScript/Next.js:

# Desempenho do build de produção
npm run build && npm run analyze  # Analisador de bundle, se disponível

# Validação de segurança de tipo
npx tsc --noEmit --strict        # Verificação estrita do TypeScript

# Verificações específicas do Next.js
npm run lint:next                # Regras de linting do Next.js, se disponíveis

# Exemplos de Validação do Servidor MCP:
# Playwright MCP (para testes E2E)
playwright-mcp --test-user-flows --browser chromium

# Performance MCP (para auditorias Lighthouse)
lighthouse-mcp --url http://localhost:3000 --audit performance

# Accessibility MCP (para testes de acessibilidade)
axe-mcp --scan http://localhost:3000/{pages}

# Validação Personalizada de TypeScript/React
# Testes de integração com React Testing Library
# Testes de regressão visual com Storybook (se disponível)
# Conformidade com o modo estrito do TypeScript

# Esperado: Todas as validações criativas passam, padrões de desempenho/acessibilidade atendidos
```

## Checklist de Validação Final

### Validação Técnica

- [ ] Todos os 4 níveis de validação concluídos com sucesso
- [ ] Todos os testes passam: `npm test`
- [ ] Sem erros de linting: `npm run lint`
- [ ] Sem erros de tipo: `npx tsc --noEmit`
- [ ] Sem problemas de formatação: `npm run format --check`
- [ ] O build de produção é bem-sucedido: `npm run build`

### Validação da Feature

- [ ] Todos os critérios de aceite da seção "O quê" foram atendidos
- [ ] Teste manual bem-sucedido: [comandos específicos do Nível 3]
- [ ] Casos de erro tratados graciosamente com tipos de erro TypeScript adequados
- [ ] Pontos de integração funcionam conforme especificado
- [ ] Requisitos da persona do usuário satisfeitos (se aplicável)

### Validação da Qualidade do Código

- [ ] Segue os padrões e convenções de nomenclatura de TypeScript/React existentes
- [ ] A localização dos arquivos corresponde à estrutura de árvore da base de código desejada
- [ ] Anti-padrões evitados (verifique na seção de Anti-Padrões)
- [ ] Dependências gerenciadas corretamente com as tipagens TypeScript corretas
- [ ] Alterações de configuração integradas corretamente

### Específico de TypeScript/Next.js

- [ ] Interfaces e tipos TypeScript adequados definidos
- [ ] Padrões de componente Servidor/Cliente seguidos corretamente
- [ ] Diretivas 'use client' usadas apropriadamente
- [ ] Rotas de API seguem os padrões do App Router do Next.js
- [ ] Sem incompatibilidades de hidratação entre a renderização do servidor/cliente

### Documentação e Implantação

- [ ] O código é autodocumentado com tipos TypeScript claros
- [ ] Interfaces de props devidamente documentadas
- [ ] Variáveis de ambiente documentadas se novas forem adicionadas

---

## Anti-Padrões a Evitar

- ❌ Não crie novos padrões quando os existentes funcionam
- ❌ Não pule a validação porque "deveria funcionar"
- ❌ Não ignore testes que falham - corrija-os
- ❌ Não use 'use client' desnecessariamente - adote os Componentes de Servidor
- ❌ Não fixe valores que deveriam estar em configuração
- ❌ Não capture todas as exceções - seja específico
