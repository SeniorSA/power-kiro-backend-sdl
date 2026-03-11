---
name: "power-kiro-backend-sdl"
displayName: "Senior Backend SDL Architecture"
description: "Guia completo da arquitetura backend dos microsserviços da Senior Sistemas. Cobre SDL, EDL, PDL, geração de código, padrões de implementação Java e convenções do projeto."
keywords: ["sdl", "edl", "pdl", "backend", "senior", "java", "microservices"]
author: "Senior Sistemas"
---

# Senior Backend SDL Architecture

## Overview

Este power documenta a arquitetura completa dos microsserviços backend da Senior Sistemas. Os projetos backend seguem uma abordagem de code-generation-first, onde três DSLs proprietárias (SDL, EDL, PDL) definem o contrato, a persistência e as propriedades do serviço, e plugins Maven geram automaticamente toda a camada de comunicação, DTOs, repositórios e interfaces CRUD.

O desenvolvedor escreve apenas a lógica de negócio customizada (validators, events, actions, queries, managers, services) sobre as interfaces geradas.

## Available Steering Files

- **sdl-reference** — Referência completa da linguagem SDL (Service Definition Language): tipos, entidades, endpoints, eventos, sinais
- **edl-reference** — Referência da linguagem EDL (Entity Definition Language): mapeamento de entidades para banco, relacionamentos, CRUD gerado, entidades externas
- **java-patterns** — Padrões de implementação Java: estrutura de pacotes, validators, events, actions, queries, managers, services, integração ERPx
- **sdl-properties-reference** — Referência completa de todas as propriedades do arquivo `sdl.properties`: geração de código, auditoria, segurança, validação, customização, versões de dependências
- **entity-data-patterns** — Padrões avançados de entidades: customização de campos dinâmicos, internacionalização (i18n), OData, filtros de abrangência (Hibernate Filters), extensão de repositórios, override de CRUD, facades (APIs de fachada), testes de contrato, auditoria, UUID/sequencial, readOnly, APIs REST geradas

Utilize `readSteering` para carregar o guia específico conforme a necessidade.

## Arquitetura Geral

### Domínio e Serviços

Cada microsserviço pertence a um domínio (ex: `crm`, `hcm`, `erp`). Cada serviço é um microsserviço independente com seu próprio repositório, deploy e schema de banco (compartilhado via entidades externas). O domínio é identificado pelo prefixo do repositório e dos pacotes Java.

### Modelo de Comunicação (Bridge + Messaging)

Os microsserviços backend são **privados** — eles **não expõem APIs REST diretamente**. Toda requisição externa passa por um serviço de **bridge** que converte a chamada REST em uma mensagem no RabbitMQ. O microsserviço consome essa mensagem, processa e responde via messaging.

Por isso, para criar qualquer endpoint (action, query, signal), o desenvolvedor:

1. Define a primitiva no arquivo `main.sdl` (contrato do serviço)
2. Executa `mvn clean generate-sources` para gerar a interface handler correspondente
3. Implementa a interface handler em uma classe Java no módulo `java/impl/`

A organização das implementações segue a convenção de **um package por tipo de primitiva**:

| Tipo SDL | Package de implementação | Anotação       |
| ----------| --------------------------| ----------------|
| `action` | `actions/`               | `@HandlerImpl` |
| `query`  | `queries/`               | `@HandlerImpl` |
| `signal` | `signals/`               | `@HandlerImpl` |

Cada primitiva SDL gera uma interface handler (ex: `DoSomething` gera `DoSomethingHandler`). A classe de implementação deve ficar no package correspondente ao tipo e ser anotada com `@HandlerImpl`.

### Validators de CRUD (EDL)

Diferente das primitivas SDL (actions, queries, signals), os validators são gerados a partir do arquivo `main.edl`. Cada entidade **interna** (não externa) pode ter o atributo `generateCustomValidator`. Por padrão esse atributo é `false`. Quando definido como `true`, o gerador cria uma interface `{Entity}CrudValidator` com os métodos `beforeCreate`, `beforeUpdate` e `beforeDelete`.

O fluxo para criar um validator:

1. No `main.edl`, definir `generateCustomValidator: true` na entidade interna desejada
2. Executar `mvn clean generate-sources` para gerar a interface `{Entity}CrudValidator`
3. Implementar a interface em uma classe no package `validators/` do módulo `java/impl/`
4. A classe deve ser anotada com `@Service` (não `@HandlerImpl`)

| Origem | Atributo EDL | Package de implementação | Anotação |
|--------|-------------|--------------------------|----------|
| Entidade interna com `generateCustomValidator: true` | `main.edl` | `validators/` | `@Service` |

Validators só se aplicam a entidades internas (próprias do serviço). Entidades externas não geram CRUD, portanto não geram validators.

### Repositórios Customizados (EDL)

Cada entidade no `main.edl` também possui o atributo `enableNoRepositoryBean`. Por padrão é `false`. Quando definido como `true`, o gerador cria uma interface base `{Entity}BaseRepository` no subprojeto `server/`, mas **não registra o bean Spring automaticamente** — o desenvolvedor deve criar uma interface no módulo `java/impl/` que estende essa interface base.

O fluxo para criar um repositório customizado:

1. No `main.edl`, definir `enableNoRepositoryBean: true` na entidade desejada
2. Executar `mvn clean generate-sources` para gerar a interface `{Entity}BaseRepository` no subprojeto `server/`
3. Criar uma interface no package `database/repositories/` do módulo `java/impl/` que estende `{Entity}BaseRepository`
4. Adicionar queries customizadas (Spring Data derived queries, `@Query`, etc.) nessa interface

| Origem | Atributo EDL | Package de implementação | Estende |
|--------|-------------|--------------------------|---------|
| Entidade com `enableNoRepositoryBean: true` | `main.edl` | `database/repositories/` | `{Entity}BaseRepository` |

Isso permite adicionar queries JPA customizadas sem perder o CRUD gerado, já que a interface base já contém os métodos padrão.

### Estrutura de Arquivos do Projeto

```
{domain}-{service}-backend/
├── main.sdl              # Contrato do serviço (endpoints, types, entities)
├── main.edl              # Mapeamento de entidades (banco, CRUD, relacionamentos)
├── main.pdl              # Propriedades configuráveis
├── sdl.properties        # Configurações de geração de código
├── pom.xml               # Maven POM raiz (plugins SDL/EDL/PDL)
└── java/
    ├── pom.xml           # POM pai dos módulos Java
    ├── client/           # Módulo client — 100% GERADO, NÃO EDITAR
    │   ├── src/          # Código gerado (não editar)
    │   └── src-gen/      # Código gerado automaticamente
    ├── server/           # Módulo server — 100% GERADO, NÃO EDITAR
    │   ├── src/          # Código gerado (não editar)
    │   └── src-gen/      # Código gerado automaticamente
    └── impl/             # Módulo de implementação — ÚNICO EDITÁVEL PELO DESENVOLVEDOR
        ├── src/main/java/br/com/senior/
        │   ├── {Domain}{Service}Server.java           # Classe main do serviço
        │   ├── {Domain}{Service}BeanConfiguration.java # Configuração de beans Spring
        │   └── {domain}/{service}/
        │       ├── actions/       # Implementação de actions SDL
        │       ├── queries/       # Implementação de queries SDL
        │       ├── signals/       # Implementação de signals SDL
        │       ├── events/        # Handlers de eventos (CRUD e cross-service)
        │       ├── validators/    # Validators de CRUD (beforeCreate, beforeUpdate, beforeDelete)
        │       ├── managers/      # Lógica de negócio reutilizável
        │       ├── services/      # Serviços auxiliares
        │       ├── database/      # Repositórios e configuração de banco
        │       ├── constants/     # Constantes
        │       ├── dto/           # DTOs internos
        │       └── utils/         # Utilitários
        ├── src/main/resources/
        │   ├── {domain}_{service}.resources.json  # Configuração de recursos
        │   └── translation/                        # Arquivos de tradução i18n
        └── src/test/             # Testes
```

### Fluxo de Geração de Código

1. O desenvolvedor edita `main.sdl`, `main.edl` e `main.pdl`
2. `mvn generate-sources` executa os plugins:
   - `sdl-maven-plugin` — Gera DTOs, interfaces de endpoints, constantes
   - `xtext-maven-plugin` — Processa EDL (entidades JPA, repositórios, CRUD) e PDL (propriedades)
3. Código gerado vai para `java/client/src-gen/` e `java/server/src-gen/`
4. O desenvolvedor implementa as interfaces geradas em `java/impl/src/main/`

### Regeneração de Código (IMPORTANTE)

Sempre que qualquer um dos arquivos abaixo for alterado, é **obrigatório** executar `mvn clean generate-sources` na raiz do projeto para regenerar o código:

- `main.sdl` — Contrato do serviço
- `main.edl` — Mapeamento de entidades
- `main.pdl` — Propriedades configuráveis
- `sdl.properties` — Configurações de geração
- `pom.xml` (raiz) — Dependências e versões dos plugins de geração

```bash
mvn clean generate-sources
```

Sem essa regeneração, o código em `client/` e `server/` ficará desatualizado em relação às definições, causando erros de compilação ou comportamento inesperado. **Após qualquer edição nesses arquivos, sempre execute o comando antes de continuar a implementação em `java/impl/`.**

### Stack Tecnológica

- Java 17
- Spring Boot (via Senior Service Model v32.4.1)
- Hibernate 6.5.2 / JPA
- PostgreSQL
- Senior Messaging (v7.4.0) — comunicação assíncrona entre serviços
- Bean Validation (Hibernate Validator 8.0.1)
- Lombok
- TranslationHub API — internacionalização
- Flyway — migrations de banco

### Configurações de Geração (sdl.properties)

O arquivo `sdl.properties` na raiz do projeto controla o que é gerado:

```properties
# Identificação
generator.app.name={domain}-{service}
generator.java.baseArtifactId={domain}-{service}
generator.app.version=X.Y.Z

# Geração Java
generator.java=true
generator.java.entity=true
generator.edl=true
generator.java.pdl=true
generator.postgresql=true

# Versões do framework Senior
generator.java.serviceModel.version=32.4.1
generator.java.messaging.version=7.4.0

# Validação
generator.java.validator.strategy=bean-validation

# Auditoria
generator.java.entity-auditing=true
generator.auditing-fields.hide=true

# Artefatos gerados
generator.swagger=true
generator.wsdl=true
generator.xsd=true
```

## Conceitos Fundamentais

### Entidades Próprias vs Externas

- **Entidade própria** — Definida no SDL e EDL do serviço. O serviço é dono da tabela e gera CRUD completo.
- **Entidade externa** — Referencia uma tabela de outro serviço. Marcada com `external entity` no EDL e `externalEntityInfo` apontando domínio/serviço de origem. Apenas leitura, sem CRUD gerado.

### Comunicação entre Serviços

Os serviços se comunicam via eventos assíncronos (Senior Messaging):
- Quando uma entidade é criada/atualizada/deletada, eventos são publicados automaticamente (se `generateEvent: [all]` no EDL)
- Outros serviços podem escutar esses eventos implementando interfaces `@SubscriptionDescription`
- Exemplo: o serviço `account` escuta `BusinessProposalCreated` do serviço `business`

### Integração ERPx Foundation

Muitas entidades são sincronizadas com o ERP legado via classes `SendErpxFoundation`:
- Padrão: interface em `services/senderpx/interfaces/` + implementação em `services/senderpx/`
- Chamadas tipicamente no `beforeCreate`/`beforeUpdate` dos validators

### Facades (APIs de Fachada)

Facades são um recurso da SDL que permite expor APIs RESTful (CRUDL) sem gerar persistência direta. O desenvolvedor implementa toda a lógica. São declaradas na seção `facades {}` do SDL e geram endpoints REST com verbos HTTP padrão. Vantagens: não expõem a base, permitem versionamento (`pessoa__2`), permitem API Composition. Consulte o steering `entity-data-patterns` para detalhes completos.

### Customização de Entidades

Por padrão, toda entidade SDL é customizável (`custom entity`), permitindo campos dinâmicos via atributo `custom` no payload JSON. Use `fixed entity` para desabilitar. Campos customizados são armazenados em formato JSON (recomendado) ou XML na coluna `ext`. Consulte o steering `entity-data-patterns` para detalhes.

### Visibilidade Pública de APIs

Primitivas podem ser marcadas como `public` na SDL para exposição no portal de desenvolvedor:
```
public query getCustomProperty { ... }
```
Requer `generator.publicSwagger=true` no `sdl.properties`. APIs públicas devem ser submetidas ao Comitê de Design de APIs.

### Testes de Contrato

A SDL gera testes automáticos que detectam quebras de contrato em primitivas públicas. Comparam metadados entre versões do `sd.json`. Consulte o steering `entity-data-patterns` para configuração e execução.

## Boas Práticas

### Geração de Código
- **NUNCA editar nada nos módulos `client/` e `server/`** — ambos são 100% gerados e sobrescritos a cada `mvn generate-sources`. Isso inclui tanto `src/` quanto `src-gen/` desses módulos.
- O **único módulo editável** pelo desenvolvedor é `java/impl/` — toda lógica de negócio vai em `java/impl/src/main/`
- Alterações manuais no `pom.xml` do módulo pai (`java/pom.xml`) também são desaconselhadas e serão perdidas na próxima geração

### Implementação Java
- Usar `@HandlerImpl` para implementações de endpoints SDL (actions, queries, signals)
- Usar `@Service` do Spring para validators de CRUD
- Usar Lombok (`@RequiredArgsConstructor`, `@FieldDefaults`, `@Slf4j`) em todas as classes
- Usar `TranslationHubApi` para mensagens internacionalizadas

### Design de APIs SDL
- Manter DTOs do SDL apenas na camada de comunicação, converter para tipos internos
- Documentar todos os elementos no SDL com blocos de documentação entre aspas
- Não expor o schema do banco como entidades SDL — o esquema interno deve evoluir independentemente
- Usar entidades com moderação — prefira endpoints com propósito específico
- Se dois endpoints usam payloads parecidos mas subconjuntos diferentes, use payloads independentes (desacoplamento > reuso)
- Não reusar DTOs gerados além da camada de comunicação — implemente tipos internos independentes
- Não expor detalhes internos da aplicação em SDL
- Considerar facades ao invés de entidades para APIs públicas

### Divisão de Serviços
- Olhe para o negócio: se evoluem diferente, serviços diferentes
- Olhe para runtime: se escalam diferente, deploys diferentes
- Olhe para o time: se são equipes diferentes, serviços diferentes

## Troubleshooting

### Erro: "Entity not found" ao referenciar entidade de outro serviço
- Verificar se a entidade está declarada como `external entity` no EDL
- Verificar se `externalEntityInfo` aponta para o domínio e serviço corretos
- Verificar se a tabela existe no banco compartilhado

### Erro: Código gerado desatualizado
- Executar `mvn clean generate-sources` para regenerar
- Verificar se as versões dos plugins no `pom.xml` estão corretas

### Erro: Validator não é chamado
- Verificar se `generateCustomValidator: true` está no EDL da entidade
- Verificar se a classe implementa a interface `{Entity}CrudValidator` gerada
- Verificar se está anotada com `@Service`

### Erro: Evento não é recebido
- Verificar se `generateEvent: [all]` está no EDL da entidade emissora
- Verificar se a interface do listener tem `@SubscriptionDescription` com domínio/serviço/evento corretos
- Verificar se a implementação tem `@HandlerImpl`

## Launch Configuration (VS Code / Kiro)

Cada projeto backend precisa de launch configurations para execução local. As configurações ficam em `.vscode/launch.json` na raiz do workspace. Existem dois ambientes possíveis: **Leaf** (cloud Senior) e **On-Premise** (instalação local do cliente).

### Variáveis de Ambiente Obrigatórias

As variáveis `BROKER_*` são **obrigatórias em ambos os ambientes** para o serviço iniciar, pois configuram a conexão com o message broker (RabbitMQ) usado pela Senior Messaging. **Sempre solicite ao usuário os valores de cada uma antes de criar a configuração:**

| Variável | Descrição | Obrigatório em | Exemplo |
|----------|-----------|----------------|---------|
| `BROKER_HOST` | Host do RabbitMQ | Leaf, On-Premise | `tools-leaf.senior.com.br` |
| `BROKER_PORT` | Porta do RabbitMQ | Leaf, On-Premise | `5672` |
| `BROKER_USER` | Usuário de autenticação | Leaf, On-Premise | `admin` |
| `BROKER_PASS` | Senha de autenticação | Leaf, On-Premise | `admin` |
| `TENANT` | Identificador do tenant | On-Premise | `meu-tenant` |
| `VIRTUAL_HOST` | Virtual host do RabbitMQ | On-Premise | `/` |

### Workflow para Criar Launch Configuration

1. Identificar o nome do serviço (ex: `account`, `business`, `collaborator`, `schedule`, `company`)
2. Perguntar ao usuário **qual ambiente** deseja configurar: **Leaf**, **On-Premise** ou **ambos**
3. **Perguntar ao usuário** os valores de `BROKER_HOST`, `BROKER_PORT`, `BROKER_USER` e `BROKER_PASS`
4. Se o ambiente for **On-Premise**, perguntar também os valores de `TENANT` e `VIRTUAL_HOST`
5. Localizar a classe main do serviço em `java/impl/src/main/java/br/com/senior/` — segue o padrão `{Domain}{Service}Server.java`
6. Criar ou atualizar o arquivo `.vscode/launch.json` na raiz do workspace, adicionando a(s) configuração(ões) ao array `configurations`

### Ambiente Leaf

Ambiente cloud da Senior. Usa apenas as variáveis `BROKER_*`.

```jsonc
{
    "type": "node-terminal",
    "request": "launch",
    "name": "{Domain}{Service} - Leaf",
    "command": "cd {domain}-{service}-backend/java/impl && mvn exec:java -Dexec.mainClass=br.com.senior.{Domain}{Service}Server -Duser.timezone=GMT -Ddb.migration.ondemand=true",
    "env": {
        "BROKER_HOST": "<solicitar ao usuário>",
        "BROKER_USER": "<solicitar ao usuário>",
        "BROKER_PASS": "<solicitar ao usuário>",
        "BROKER_PORT": "<solicitar ao usuário>"
    }
}
```

### Ambiente On-Premise

Ambiente de instalação local. Além das variáveis `BROKER_*`, requer `TENANT` e `VIRTUAL_HOST` para identificar o tenant e o virtual host do RabbitMQ na infraestrutura do cliente.

```jsonc
{
    "type": "node-terminal",
    "request": "launch",
    "name": "{Domain}{Service} - On-Premise",
    "command": "cd {domain}-{service}-backend/java/impl && mvn exec:java -Dexec.mainClass=br.com.senior.{Domain}{Service}Server -Duser.timezone=GMT -Ddb.migration.ondemand=true",
    "env": {
        "BROKER_HOST": "<solicitar ao usuário>",
        "BROKER_USER": "<solicitar ao usuário>",
        "BROKER_PASS": "<solicitar ao usuário>",
        "BROKER_PORT": "<solicitar ao usuário>",
        "TENANT": "<solicitar ao usuário>",
        "VIRTUAL_HOST": "<solicitar ao usuário>"
    }
}
```

### Convenções de Nomenclatura

- O `name` deve seguir o padrão `{Domain}{Service} - {Ambiente}` onde `{Ambiente}` é `Leaf` ou `On-Premise`
- A classe main segue o padrão `br.com.senior.{Domain}{Service}Server` com domínio e serviço em PascalCase
- O diretório do projeto segue o padrão `{domain}-{service}-backend` com domínio e serviço em kebab-case

### Regras

- **Nunca criar a configuração sem antes perguntar os valores das variáveis BROKER_*** — o serviço não inicia sem elas
- **Para On-Premise, também perguntar TENANT e VIRTUAL_HOST** — são obrigatórias nesse ambiente
- Se o `.vscode/launch.json` já existir, adicionar a(s) nova(s) configuração(ões) ao array `configurations` existente sem remover as demais
- Se o usuário informar que quer reutilizar os mesmos valores de broker de outra configuração já existente no launch.json, ler os valores de lá
- Sempre incluir `-Duser.timezone=GMT` e `-Ddb.migration.ondemand=true` nos argumentos do Maven
