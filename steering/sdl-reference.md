# SDL — Service Definition Language: Referência Completa

## O que é SDL

SDL (Service Definition Language) é a linguagem proprietária da Senior para especificar contratos de serviços. Funciona como WSDL, Swagger ou Thrift — define o que o serviço expõe externamente. **SDL não é uma linguagem de programação**, apenas especificação.

O arquivo `main.sdl` é a fonte da verdade do contrato do serviço.

## Estrutura Básica

```
domain <nome_dominio>("Label do Domínio")

"Descrição do serviço"
service <nome_servico>("Label do Serviço") {

    endpoints {
        // actions, queries, signals
    }

    events {
        // eventos publicados
    }

    types {
        // enumerations, records
    }

    entities {
        // entidades de negócio
    }
}
```

## Tipos Pré-definidos

| Tipo           | Encoding       | Exemplo JSON                           |
|----------------|----------------|----------------------------------------|
| string         | UTF-8          | "texto"                                |
| boolean        | -              | true / false                           |
| integer        | -              | 100, -5                                |
| double         | -              | 4.3, -2.1                              |
| date           | ISO_LOCAL_DATE | "2016-03-29"                           |
| dateTime       | ISO_DATE_TIME  | "2016-03-29T12:56:57.155Z"             |
| localDateTime  | ISO_DATE_TIME  | "2016-03-29T12:56:57.155"              |
| money          | -              | 10.220                                 |
| binary         | Base64         | "AAECAWQF"                             |
| time           | ISO_LOCAL_TIME | "09:56:57.158"                         |
| uuid           | UTF-8          | "ef7e45b1-0652-4546-ab99-2069915c21fe" |

### Configurações de Campos

```
name: string(255)                          // tamanho máximo
price: money minValue:1.0 maxValue:1000    // valor mínimo/máximo
isNew: boolean? default:true               // valor padrão
name: string i18n                          // internacionalizável
salary: double secret                      // criptografável
count: integer? minValue:1 maxValue:10 default:1  // combinação
```

## Modificadores de Campo

- `?` — Campo opcional (nullable)
- `*` — Campo multivalorado (lista/coleção)
- `* ?` — Lista opcional

Exemplos do projeto:
```
"Nome Fantasia"
tradeName: string(255) ?          // opcional

"Itens"
items: businessProposalItem * ?   // lista opcional de itens

"Código"
code: integer minValue:0 maxValue:999999999  // com validação
```

## Enumerações

```
"Situação"
enumeration statusEnum {
    "Ativo"
    ACTIVE

    "Inativo"
    INACTIVE

    "Excluído"
    DELETED
}
```

Cada valor pode ter um bloco de documentação. No EDL, `enumType: string` faz com que o valor seja persistido como string no banco.

## Records

Records são tipos estruturados usados como payloads de endpoints. Não geram tabela no banco.

```
"Checagens"
record checkRecord {
    "Nome"
    name: string

    "Situação"
    status: statusHealthcheckEnum
}
```

Records podem referenciar outros records, enumerações e tipos pré-definidos.

### Herança de Records

Um record pode estender outro:

```
record orderPaymentDetails {
    paymentNumber: string
    orderId: string
}
record creditCardPayment extends orderPaymentDetails {
    cardType: cardType
}
record bankTransferPayment extends orderPaymentDetails {
    bankNumber: integer
    branch: string
    account: string
}
```

O efeito é similar a definir os campos herdados explicitamente. Para alguns geradores, a herança é refletida usando herança da linguagem alvo.

### Padrão Map com Records

Records podem simular mapas:

```
record map {
    key: string
    value: string
}
```

Retorna um array de objetos `{key, value}` ao invés de um mapa nativo.

## Entidades

Entidades representam estruturas de negócio persistidas. O primeiro campo é a chave primária por convenção.

```
"Negócio"
private entity business {
    "Identificador"
    id: uuid ?

    "Nome"
    name: string(255)

    "Filial"
    branch: branch              // referência a outra entidade

    "Propostas"
    proposals: businessProposal * ?   // composição (mestre-detalhe)
}
```

### Visibilidade

- `private entity` — Visibilidade privada (padrão). Pode sofrer quebra de compatibilidade sem aviso.
- `entity` (sem private) — Visibilidade pública. Compatibilidade deve ser mantida.

### Referências entre Entidades

- Campo simples: `branch: branch` — ManyToOne
- Campo multivalorado: `proposals: businessProposal * ?` — OneToMany (composição)

### Palavras Reservadas como Identificadores

Use `^` para escapar palavras reservadas:
```
"Serviço"
private entity ^service { ... }

"Tipo"
^type: businessType ?
```

## Endpoints

### Actions (com efeito colateral)

```
"Duplicar uma proposta"
private action duplicateBusinessProposal {
    in {
        "Id da Proposta a ser duplicada"
        proposalId: string
    }
    out {
        "Id da nova Proposta"
        newProposalId: string
    }
}
```

### Queries (sem efeito colateral, readonly)

```
"Buscar próxima ordem do estágio"
private query getNextBusinessFunnelStageSort {
    in {
        "Identificador do funil de vendas"
        funnelId: string
    }
    out {
        "Próxima ordem"
        nextSort: integer
    }
}
```

### Signals (comunicação unidirecional assíncrona)

```
"Publica o evento de envio do pedido"
private signal publishSendOrder {
    in {
        "Identificador da Proposta"
        businessProposalId: string
    }
}
```

### Events (publicação assíncrona para múltiplos interessados)

```
"Enviar pedido"
private event sendOrder {
    payload {
        "Identificador da Proposta"
        businessProposalId: string
    }
}
```

### Metadata em Endpoints

```
private query healthcheck {
    metadata {
        "Prioridade Alta"
        priority : HIGHEST
    }
    out { ... }
}
```

### Extension Points

Extension points são endpoints que o serviço espera que outros serviços implementem. Declarados em seção `extensionPoints` ao invés de `endpoints`:

```
extensionPoints {
    action processPayment {
        in { orderId: string  amount: money }
        out { success: boolean }
    }
}
```

Diferenças: não aparecem no WSDL/Swagger do serviço, pois não são implementados pelo próprio serviço.

### Facades (APIs de Fachada)

Facades permitem expor APIs RESTful (CRUDL) sem gerar persistência. Declaradas na seção `facades`:

```
facades {
    facade pessoa {
        generateEvent: [onCreate, onUpdate, onDelete]
        generateCommands: [create, update, retrieve, list, delete]
        securityType: secure
        in {
            id: uuid?
            nome: string
        }
        out {
            retorno: string
        }
    }
}
```

Propriedades opcionais:
- `generateEvent` — Gera interfaces de eventos (onCreate, onUpdate, onDelete)
- `generateCommands` — Seleciona quais verbos HTTP gerar (por padrão todos)
- `securityType` — `secure` (padrão, gera @SecureResource) ou `anonymous`
- `enableHandlerImplAnnotation` — `false` para customizar o Handler
- `targets` — Facilita comunicação com outros projetos
- `metadata { deprecated: "2022-10-10" }` — Marca como descontinuada
- `responses { 400: "Mensagem" }` — Documenta responses da API

Versionamento: adicione `__2` ao nome (`pessoa__2`).

Campos `in` aceitam tipos pré-definidos, enums, records e outras facades. Não aceitam entidades.

### Visibilidade Pública

Primitivas podem ser marcadas como `public` para exposição no portal de desenvolvedor:

```
public query getCustomProperty {
    in { propertyKey: string }
    out customPropertyValue
}
```

Requer `generator.publicSwagger=true` no `sdl.properties`.

## Blocos de Documentação

Todo elemento pode ser documentado com texto entre aspas antes da declaração:

```
"Este é o bloco de documentação do campo"
name: string(255)
```

Blocos de documentação são processados pelos geradores e aparecem no Swagger, WSDL, etc.

## Convenções do Projeto

### Nomenclatura

- Domínio: identificador do domínio em lowercase (ex: `crm`, `hcm`, `erp`)
- Serviços: camelCase (`account`, `business`, `company`, `collaborator`)
- Entidades: camelCase (`businessProposal`, `accountDefinition`)
- Enumerações: camelCase com sufixo `Enum` (`statusEnum`, `businessProposalStatusEnum`)
- Campos: camelCase (`documentNumber`, `closingForecastDate`)
- Valores de enum: UPPER_SNAKE_CASE (`NATURAL_PERSON`, `CLOSED_WON`)

### Padrões Comuns

1. Toda entidade tem `id: uuid ?` como primeiro campo
2. Entidades com ciclo de vida têm `status: statusEnum`
3. Referências pai-filho usam campo opcional no filho: `business: business ?`
4. Listas de filhos usam `* ?`: `items: businessProposalItem * ?`
5. Entidades compartilhadas entre serviços são declaradas em ambos os SDLs (com campos relevantes para cada contexto)

### Entidades Compartilhadas

Entidades como `company`, `branch`, `collaborator`, `account` aparecem em múltiplos SDLs. Cada serviço declara apenas os campos que precisa. O EDL define qual serviço é o "dono" via `externalEntityInfo`.
