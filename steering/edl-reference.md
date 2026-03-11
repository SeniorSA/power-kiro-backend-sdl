# EDL — Entity Definition Language: Referência Completa

## O que é EDL

EDL (Entity Definition Language) complementa o SDL definindo como as entidades são mapeadas para o banco de dados. Controla geração de CRUD, relacionamentos JPA, nomes de tabelas/colunas, validadores customizados, eventos e configurações de lookup/busca.

O arquivo `main.edl` é processado pelo plugin Xtext e gera entidades JPA, repositórios Spring Data e handlers de CRUD automaticamente.

## Estrutura Básica

```
domain {domain}

entities {
    // Configurações globais
    handlerConfig {
        enableHandlerActionListener: false
    }
    enableNoRepositoryBean: false
    securityType: secure
    generateExtraResources: true
    enumType: string
    requestSizeLimit: 250
    enableExternalAnnotation: true

    // Auditoria global
    auditing {
        createBy: attributeName=createdBy columnName=created_by
        createdDate: attributeName=createdAt columnName=created_at
        lastModifiedBy: attributeName=changedBy columnName=changed_by
        lastModifiedDate: attributeName=changedAt columnName=changed_at
    }
}

service <nome_servico> {
    entities {
        // Definições de entidades
    }
}
```

## Configurações Globais

| Configuração                | Descrição                                              |
|-----------------------------|--------------------------------------------------------|
| `securityType: secure`      | Endpoints protegidos por autenticação                  |
| `enumType: string`          | Enums persistidos como string no banco                 |
| `requestSizeLimit: 250`     | Limite de registros por requisição                     |
| `enableExternalAnnotation`  | Habilita anotações externas nas entidades              |
| `generateExtraResources`    | Gera recursos adicionais (OData, etc.)                 |

## Auditoria

Configuração global que adiciona campos de auditoria a todas as entidades (exceto as desabilitadas no `sdl.properties`):

- `created_by` / `createdBy` — Quem criou
- `created_at` / `createdAt` — Quando criou
- `changed_by` / `changedBy` — Quem alterou por último
- `changed_at` / `changedAt` — Quando alterou por último

Para desabilitar auditoria em entidades específicas, no `sdl.properties`:
```properties
generator.java.entity-auditing.currency=false
generator.java.entity-auditing.country=false
```

## Entidade Própria (com CRUD)

```
entity account {
    tableName: account
    generateCRUD: true
    generateEvent: [all]
    enableNoRepositoryBean: true
    generateCustomValidator: true

    generateValue {
        enabled: false
    }

    unique {
        uk_account_code {
            columns: [code]
        }
    }

    fields {
        id: { hidden: true }
        stage: { columnName: stage_id }
        origin: { columnName: origin_id }
    }

    relationships {
        ManyToOne(stage) {
            type: aggregation
        }
        OneToMany(definitions) {
            type: composition
            opposite: account
        }
    }

    lookup {
        displayFields: [code, name, stage]
        searchFields: [code, name, stage]
    }

    advancedSearch {
        displayFields: [id]
        searchFields: [id]
    }
}
```

### Propriedades da Entidade

| Propriedade              | Descrição                                                    |
|--------------------------|--------------------------------------------------------------|
| `tableName`              | Nome da tabela no banco                                      |
| `generateCRUD: true`     | Gera endpoints Create, Read, Update, Delete, List            |
| `generateEvent: [all]`   | Gera eventos para todas as operações CRUD                    |
| `enableNoRepositoryBean` | Permite criar repositório customizado (sem bean padrão)      |
| `generateCustomValidator`| Gera interface `{Entity}CrudValidator` para validação custom  |
| `generateValue.enabled`  | Se `false`, desabilita geração automática de valores (ex: ID)|

### Campos (fields)

```
fields {
    id: { hidden: true }                    // Campo oculto na API
    stage: { columnName: stage_id }         // Nome da coluna FK no banco
    company: { columnName: company_id }
}
```

- `hidden: true` — Campo não aparece em lookups/buscas
- `columnName` — Nome da coluna no banco (usado para FKs)

### Constraints Únicas

```
unique {
    uk_account_code {
        columns: [code]
    }
    uk_account_definition_account_branch {
        columns: [account, branch]
    }
}
```

### Relacionamentos

```
relationships {
    // Muitos-para-um (FK na tabela atual)
    ManyToOne(stage) {
        type: aggregation
    }

    // Um-para-muitos (FK na tabela filha)
    OneToMany(definitions) {
        type: composition
        opposite: account    // campo na entidade filha que referencia o pai
    }
}
```

**Tipos de relacionamento:**
- `aggregation` — Referência simples (a entidade referenciada tem ciclo de vida independente)
- `composition` — Composição (mestre-detalhe, a entidade filha depende do pai)

### Lookup e Advanced Search

```
lookup {
    displayFields: [code, name]    // Campos exibidos no lookup
    searchFields: [code, name]     // Campos pesquisáveis no lookup
}

advancedSearch {
    displayFields: [code, name, documentNumber]
    searchFields: [code, name, documentNumber]
}
```

Lookups podem ser customizados dentro de relacionamentos:
```
ManyToOne(stage) {
    type: aggregation
    advancedSearch {
        displayFields: [name]
        searchFields: [name]
    }
}
```

## Entidade Externa

Entidades externas referenciam tabelas de outros serviços. Não geram CRUD, apenas mapeamento JPA para leitura.

```
external entity account {
    tableName: account

    externalEntityInfo {
        domain: "{domain}"
        service: "account"
    }

    generateValue {
        enabled: false
    }

    fields {
        id: { hidden: true }
        stage: { columnName: stage_id }
        origin: { columnName: origin_id }
    }

    relationships {
        ManyToOne(stage) { type: aggregation }
        ManyToOne(origin) { type: aggregation }
        OneToMany(definitions) { type: composition  opposite: account }
    }

    lookup {
        displayFields: [code, name]
        searchFields: [code, name]
    }

    advancedSearch {
        displayFields: [code, name, documentNumber]
        searchFields: [code, name, documentNumber]
    }
}
```

### externalEntityInfo

```
externalEntityInfo {
    domain: "{domain}"        // Domínio do serviço dono
    service: "account"        // Nome do serviço dono
}
```

Indica que a tabela pertence a outro serviço. O serviço atual apenas lê os dados.

## Mapa de Entidades Externas

Serviços dentro de um mesmo domínio podem consumir entidades uns dos outros. Exemplo de mapeamento entre serviços:
- `company`: currency, country, state, city, company, branch
- `collaborator`: jobTitle, collaboratorGroup, collaborator, collaboratorGroupLink, collaboratorBranchLink
- `account`: account, accountStage, accountResponsible, accountDefinition, accountDefinitionStatusReason, accountAddress, accountOrigin

### Serviço `account` consome de:
- `company`: currency, country, state, city, company, branch
- `collaborator`: jobTitle, collaboratorGroup, collaborator, collaboratorGroupLink, collaboratorBranchLink
- `business`: shippingCompany, paymentTerms, paymentMethod, businessFunnel, businessFunnelStage, business, businessProposal

## Geração de Eventos

Quando `generateEvent: [all]` está configurado, o EDL gera automaticamente:
- `{Entity}Created` — Publicado após criação
- `{Entity}Updated` — Publicado após atualização
- `{Entity}Deleted` — Publicado após exclusão

Esses eventos podem ser escutados por outros serviços via `@SubscriptionDescription`.

## Geração de Validators

Quando `generateCustomValidator: true`, o EDL gera a interface:

```java
public interface {Entity}CrudValidator {
    void beforeCreate({Entity}Entity entity);
    void beforeUpdate({Entity}Entity entity);
    void beforeDelete({Entity}.Id id);
}
```

O desenvolvedor implementa essa interface com `@Service` para adicionar lógica antes das operações CRUD.

## Convenções de Nomenclatura no Banco

| Elemento SDL        | Convenção Banco              | Exemplo                          |
|---------------------|------------------------------|----------------------------------|
| Entidade            | snake_case                   | `business_proposal`              |
| Campo FK            | `{campo}_id`                 | `business_id`, `stage_id`        |
| Constraint única    | `uk_{tabela}_{campos}`       | `uk_account_code`                |
| Tabela de vínculo   | `{entidade1}_{entidade2}_link` | `business_funnel_branch_link`  |
