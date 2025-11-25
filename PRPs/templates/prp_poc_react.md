name: "Template de POC React v1 - Desenvolvimento Rápido de Protótipos"
description: |
Otimizado para criar POCs e protótipos baseados em React do zero.
Foca na validação de conceitos em vez de qualidade de produção.
Projetado para criação paralela de POCs (10+ concorrentes).
Apenas frontend com dados mockados.
Abordagem "funcionando em vez de excelente" para iteração rápida.

---

## Objetivo

**Objetivo da POC**: [Conceito específico a ser validado - ex: "Dashboard interativo para visualização de dados"]

**Entregável**: [Artefato concreto em React - componente, página, fluxo de usuário, demo de integração]

**Definição de Sucesso**: [Como você saberá que o conceito foi validado - ex: "As partes interessadas podem navegar no fluxo de trabalho principal com dados realistas"]

## Escopo e Restrições da POC

**Nível de Fidelidade**: [Demo/MVP]

- **Demo**: UI polida para apresentações a stakeholders
- **MVP**: Qualidade próxima à de produção para testes com usuários

**Obrigatório**: [Funcionalidade principal que prova o conceito]

- [ ] [A interação primária do usuário funciona]
- [ ] [Os dados chave são exibidos corretamente com dados mockados]
- [ ] [O fluxo de usuário crítico é navegável]

**Desejável**: [Features que aprimoram, mas não são críticas]

- [ ] [Interações secundárias]
- [ ] [Polimento visual aprimorado]
- [ ] [Personas/fluxos de usuário adicionais]

**Não Terá**: [Excluído explicitamente para manter o foco]

- [ ] [Integração com API real]
- [ ] [Tratamento de erros complexo]
- [ ] [Otimização de desempenho]
- [ ] [Testes abrangentes]

## Por quê

**Necessidade de Validação de Conceito**: [Qual hipótese você está testando?]

**Questão de Experiência do Usuário**: [Qual suposição de UX precisa de validação?]

**Viabilidade Técnica**: [Qual abordagem técnica precisa ser provada?]

**Valor de Negócio**: [Como esta POC impulsiona a tomada de decisão?]

## O quê

**Jornada Primária do Usuário**: [Fluxo principal passo a passo a ser demonstrado]

1. [Ação do usuário/carregamento da página]
2. [Interação do usuário com dados/UI]
3. [Resposta do sistema/navegação]
4. [Resultado/estado de conclusão]

**Interações Chave**: [Interações críticas do usuário que validam o conceito]

- [Tipo de interação]: [Comportamento esperado com dados mockados]
- [Elemento de UI]: [Feedback do usuário/resposta do sistema]

**Requisitos Visuais**: [Necessidades de UI/UX para validação eficaz do conceito]

- [Requisitos de layout/componente]
- [Necessidades de visualização de dados]
- [Especificações de elementos interativos]

### Critérios de Aceite

- [ ] **Fluxo Principal Completo**: A jornada primária do usuário funciona de ponta a ponta com dados mockados
- [ ] **Interações Chave Funcionais**: As interações críticas demonstram o conceito claramente
- [ ] **Pronto para Stakeholders**: A POC pode ser demonstrada para os tomadores de decisão
- [ ] **Validação de Conceito**: A hipótese pode ser testada com interações de usuário realistas
- [ ] **Documentação Completa**: Suposições, limitações e próximos passos documentados

## Todo o Contexto Necessário (Otimizado para POC)

### Verificação de Completude do Contexto

_Para desenvolvimento de POC: "Este contexto permite construir um protótipo funcional que valida o conceito principal?"_

### Stack de Tecnologia React

```yaml
# Requisitos da Stack de Tecnologia Atual
framework: [React 19/Next.js 15/Vite]
styling: [Tailwind CSS/CSS Modules/styled-components]
components: [shadcn/ui/Material-UI/componentes customizados]
typescript: [Modo estrito/Tipos básicos/Validação Zod]
testing: [React Testing Library/Vitest/Jest]

# Escolhas Específicas da POC
mock_data: [MSW/JSON estático/faker.js]
data_pattern: [Simulação de API REST/Mocks GraphQL/Objetos estáticos]
state_management: [useState/useReducer/Zustand (se complexo)]
routing: [React Router/Roteador Next.js/roteamento hash]
```

### Estratégia de Dados Mockados

```yaml
# Abordagem Principal de Mock
strategy: [MSW com faker.js/Arquivos JSON estáticos/Objetos fixos no código]
complexity: [Objetos simples/Dados relacionais/Estruturas aninhadas complexas]
volume:
  [Pequeno conjunto de dados para demos/Médio para testes realistas/Grande para desempenho]

# Requisitos de Dados
entities: [Listar modelos de dados chave - Usuário, Produto, Pedido, etc.]
relationships: [Como as entidades se conectam - um-para-muitos, muitos-para-muitos]
realistic_data:
  [Usar faker.js/Conteúdo de placeholder com aparência real/Exemplos específicos do domínio]
```

### Exemplos e Padrões Similares (Se Disponível)

```yaml
# LEITURA OBRIGATÓRIA - Inclua estes na sua janela de contexto
- file: [caminho/para/componente/similar.tsx]
  why: [Padrão de estrutura de componente a ser seguido]
  adapt: [O que modificar para o escopo da POC]
  critical: [Padrões chave que previnem erros comuns do React]

- url: [URL da documentação do React com seção específica]
  why: [Hooks/padrões específicos necessários para a implementação]
  critical: [Melhores práticas para prototipagem rápida]

- example: [Link para POC ou demo similar]
  why: [Inspiração de padrão UI/UX]
  adapt: [Como customizar para o seu conceito]
```

### Contexto e Restrições do Projeto

```yaml
# Ambiente de Desenvolvimento
package_manager: [npm]
build_tool: [Vite]
dev_server: [3212]


# Convenção de Estrutura de Arquivos
poc_directory: [/poc-{nome}/src/poc-{nome}//demos/{nome}]
component_pattern: [PascalCase/kebab-case/convenção do projeto existente]
```

## Plano de Implementação

### Arquitetura da POC

```
/poc-{nome}/
├── components/           # Componentes de UI principais
│   ├── ui/              # Elementos de UI reutilizáveis
│   ├── features/        # Componentes específicos de features
│   └── layout/          # Componentes de layout
├── hooks/               # Hooks customizados para dados/estado
│   ├── useMockData.ts   # Busca de dados mockados
│   └── usePocState.ts   # Estado específico da POC
├── data/                # Dados mockados e manipuladores
│   ├── mocks/           # Dados mockados estáticos
│   ├── handlers/        # Manipuladores de requisição MSW
│   └── schemas/         # Tipos TypeScript
├── pages/               # Páginas/rotas principais da POC
│   ├── index.tsx        # Ponto de entrada
│   └── demo/            # Páginas de demonstração principais
├── styles/              # Estilização específica da POC
├── tests/               # Testes básicos de fumaça
└── README.md            # Documentação da POC
```

### Tarefas de Implementação

**Tarefa 1: CRIAR base da poc-{nome}**

- SETUP: Estrutura do projeto React no diretório designado
- CONFIGURAR: Configuração do TypeScript, regras de linting, dependências básicas
- INSTALAR: Pacotes necessários (MSW, faker.js, biblioteca de UI, etc.)
- MOCK: Estrutura de dados inicial e configuração do MSW
- LOCALIZAÇÃO: Seguir as convenções de diretório do projeto
- DOCUMENTAR: Escopo da POC e instruções de configuração

**Tarefa 2: CRIAR sistema de dados mockados**

- IMPLEMENTAR: Geração de dados mockados com faker.js ou dados estáticos
- SEGUIR: Padrões de modelagem de dados do projeto (se existentes)
- CRIAR: Manipuladores MSW para simulação de API
- TIPOS: Interfaces TypeScript para todos os modelos de dados
- VALIDAR: Dados mockados cobrem todos os cenários de usuário da POC

**Tarefa 3: CRIAR componentes de UI principais**

- IMPLEMENTAR: Componentes de UI principais da POC com TypeScript
- SEGUIR: Padrões de componentes e convenções de nomenclatura existentes
- ESTILIZAR: Estilização de componentes seguindo os padrões do projeto
- PROPS: Interfaces TypeScript adequadas para todas as props
- RESPONSIVO: Design responsivo básico para mobile (se necessário)

**Tarefa 4: CRIAR páginas de fluxo de usuário**

- IMPLEMENTAR: Páginas chave para a jornada primária do usuário
- CONECTAR: Componentes com hooks de dados mockados
- NAVEGAR: Roteamento entre as telas da POC
- ESTADO: Gerenciamento de estado de interação do usuário
- DEMO: Experiência de usuário completa do caminho feliz

**Tarefa 5: CRIAR interações básicas**

- IMPLEMENTAR: Interações principais do usuário (cliques, formulários, navegação)
- LIDAR: Submissões de formulário com respostas mockadas
- FEEDBACK: Feedback do usuário para interações (estados de carregamento, confirmações)
- ERRO: Limites de erro básicos para prevenção de crashes
- ACESSIBILIDADE: Labels ARIA básicos e navegação por teclado

**Tarefa 6: CRIAR validação e documentação**

- IMPLEMENTAR: Testes básicos de fumaça para a funcionalidade principal
- VALIDAR: Teste manual do fluxo de usuário completo
- DOCUMENTAR: Suposições, limitações e descobertas da POC
- DEMO: Notas de preparação para apresentações a stakeholders
- PRÓXIMOS PASSOS: Recomendações para implementação em produção

## Loop de Validação (Otimizado para POC)

### Nível 1: Sintaxe e Build (Feedback Imediato)

```bash
# Validação de TypeScript e linting
npm run lint                     # ESLint com regras React/TS
npx tsc --noEmit                # Verificação de tipos sem build
npm run format                   # Formatação com Prettier

# Validação de build
npm run build                    # Build de produção bem-sucedido
npm run analyze                  # Análise do tamanho do bundle (se disponível)

# Esperado: Zero erros de TypeScript, build bem-sucedido, tamanho de bundle razoável
```

### Nível 2: Validação de Demo (Experiência do Usuário)

```bash
# Servidor de desenvolvimento
npm run dev                      # Servidor de desenvolvimento inicia com sucesso
# Checklist de validação manual:
# ✓ POC carrega sem erros
# ✓ Fluxo de usuário primário navegável
# ✓ Interações chave funcionam com dados mockados
# ✓ UI renderiza corretamente em desktop/mobile
# ✓ Dados mockados são exibidos de forma realista

# Testes automatizados básicos
npm test                         # Testes de fumaça passam
npm test -- --coverage           # Relatório de cobertura básico

# Captura de tela/gravação para stakeholders
# Documentar quaisquer problemas ou limitações descobertas
```

### Nível 3: Validação de Conceito (Stakeholder e Negócio)

```bash
# Preparação para demo com stakeholders
# ✓ Roteiro da demo preparado com pontos chave de discussão
# ✓ Cenários de dados mockados cobrem casos de uso realistas
# ✓ Limitações conhecidas documentadas e comunicadas
# ✓ Próximos passos e requisitos de produção identificados

# Coleta de feedback
# ✓ Sessão de feedback com stakeholders conduzida
# ✓ Reação/entendimento do usuário avaliado
# ✓ Perguntas de validação de conceito respondidas
# ✓ Critérios de tomada de decisão avaliados

# Documentação e próximos passos
# ✓ Descobertas da POC documentadas
# ✓ Requisitos de implementação em produção identificados
# ✓ Ações de acompanhamento definidas
```

## Checklist de Validação Final

### Completude Técnica

- [ ] **Modo Estrito do TypeScript**: Todos os componentes e dados devidamente tipados
- [ ] **Dados Mockados Realistas**: Cenários de dados representam o uso no mundo real
- [ ] **Estrutura de Componentes**: Seguindo as melhores práticas do React e convenções do projeto
- [ ] **Processo de Build**: A POC compila e roda sem erros
- [ ] **Testes Básicos**: Funcionalidade principal tem testes de fumaça

### Completude da Feature

- [ ] **Fluxo de Usuário Primário**: Jornada completa de ponta a ponta funciona
- [ ] **Interações Chave**: Interações críticas do usuário demonstram o conceito
- [ ] **Clareza Visual**: A UI comunica claramente o conceito sendo validado
- [ ] **Integração de Dados**: A integração de dados mockados mostra um uso realista
- [ ] **Tratamento de Erros**: Limites de erro básicos previnem crashes

### Validação de Negócio

- [ ] **Conceito Demonstrado**: A hipótese principal pode ser avaliada
- [ ] **Pronto para Stakeholders**: POC pronta para revisão dos tomadores de decisão
- [ ] **Limitações Claras**: Restrições conhecidas claramente documentadas
- [ ] **Próximos Passos Definidos**: Requisitos de produção identificados
- [ ] **Critérios de Sucesso Atendidos**: Todos os objetivos originais da POC alcançados

## Anti-Padrões de POC

### Anti-Padrões de Implementação

- ❌ **Não super-engenie**: Pule padrões de arquitetura complexos para a POC
- ❌ **Não implemente tratamento de erro completo**: Foque na demonstração do caminho feliz
- ❌ **Não crie suítes de teste abrangentes**: Apenas testes de fumaça básicos
- ❌ **Não otimize para desempenho**: Funcionalidade acima de otimização
- ❌ **Não integre APIs reais**: Exclusivamente dados mockados
- ❌ **Não construa features de produção**: Apenas implementação em nível de protótipo

### Anti-Padrões de Processo

- ❌ **Não expanda o escopo durante o desenvolvimento**: Mantenha-se nos itens "Obrigatórios" definidos
- ❌ **Não aperfeiçoe a UI**: Bom o suficiente para validação de conceito
- ❌ **Não implemente casos extremos**: Foque na jornada primária do usuário
- ❌ **Não construa para escalabilidade**: Foco em um único usuário, para demonstração

### Anti-Padrões de Comunicação

- ❌ **Não apresente como pronto para produção**: Expectativas claras de POC
- ❌ **Não esconda as limitações**: Transparente sobre o que é mockado/limitado
- ❌ **Não prometa cronogramas específicos**: As descobertas da POC informam as estimativas
- ❌ **Não pule a documentação**: Futuros desenvolvedores precisam de contexto

### FOQUE EM

- ✅ **Validação de conceito**: As partes interessadas podem avaliar a ideia principal?
- ✅ **Demonstração da jornada do usuário**: O fluxo primário funciona de ponta a ponta
- ✅ **Clareza do conceito visual**: A UI comunica efetivamente o conceito
- ✅ **Cenários de dados realistas**: Os dados mockados representam o uso real
- ✅ **Iteração rápida**: Priorize a velocidade de desenvolvimento e os ciclos de feedback
- ✅ **Limitações claras**: Documente suposições e restrições
- ✅ **Clareza nos próximos passos**: Requisitos e recomendações de produção

## Considerações sobre POCs Paralelas

### Identificação Única

- **Convenção de Nomenclatura**: `poc-{feature}-{variante}` (ex: poc-dashboard-minimo, poc-dashboard-avancado)
- **Estrutura de Diretório**: Diretório isolado por POC para prevenir conflitos
- **Estratégia Git**: Branches ou worktrees separados para desenvolvimento paralelo

### Recursos Compartilhados

- **Padrões de Dados Mockados**: Estratégias comuns de geração de dados mockados

---

**Lembre-se**: Este template otimiza para **validação rápida de conceitos** em vez de **qualidade de produção**. O objetivo é provar conceitos rapidamente e informar as decisões de desenvolvimento de produção, não construir código pronto para produção.
