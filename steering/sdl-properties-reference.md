# sdl.properties — Referência Completa de Propriedades

## O que é sdl.properties

O arquivo `sdl.properties` na raiz do projeto SDL controla toda a geração de código. Define quais linguagens, frameworks, entidades e recursos serão gerados pelos plugins Maven.

## Propriedades de Identificação

```properties
# Nome da aplicação (usado para nomear artefatos, classes Server, etc.)
generator.app.name={domain}-{service}

# Versão da aplicação
generator.app.version=1.0.0

# Artifact ID base para módulos Maven gerados
generator.java.baseArtifactId={domain}-{service}
```

## Propriedades de Geração de Linguagem

```properties
# Habilita geração Java
generator.java=true

# Desabilita geração C# e Delphi (padrão nos projetos Senior)
generator.csharp=false
generator.delphi=false
```

## Propriedades de Entidades e CRUD

```properties
# Habilita geração estendida de código para TODAS as entidades (CRUD, JPA, repositórios)
generator.java.entity=true

# Desabilita geração para uma entidade específica (apenas contrato, sem CRUD)
generator.java.entity.empresa=false

# Habilita geração para uma entidade específica (padrão quando generator.java.entity=true)
generator.java.entity.cliente=true

# Tipo de persistência de enums: STRING (nome) ou ORDINAL (posição numérica)
generator.java.entity.enumType=STRING
```

## Propriedades de EDL e PDL

```properties
# Habilita processamento do arquivo EDL (entidades JPA, relacionamentos, CRUD gerado)
generator.edl=true

# Habilita processamento do arquivo PDL (propriedades configuráveis)
generator.java.pdl=true

# Habilita geração de código para PostgreSQL
generator.postgresql=true
```

## Propriedades do Service Model

```properties
# Habilita geração compatível com Service Model
generator.java.serviceModel=true

# Versão do Service Model
generator.java.serviceModel.version=32.4.1

# Versão do Senior Messaging
generator.java.messaging.version=7.4.0
```

## Propriedades de Validação (Bean Validation)

```properties
# Estratégia de validação: bean-validation ou sdl-validation
generator.java.validator.strategy=bean-validation
```

Quando `bean-validation` está ativo, a SDL gera anotações `@NotNull`, `@Size`, `@Min`, `@Max` etc. nos DTOs e entidades JPA.

## Propriedades de Auditoria

```properties
# Habilita campos de auditoria em todas as entidades (createdBy, createdAt, changedBy, changedAt)
generator.java.entity-auditing=true

# Oculta campos de auditoria da API pública
generator.auditing-fields.hide=true

# Desabilita auditoria para entidades específicas
generator.java.entity-auditing.currency=false
generator.java.entity-auditing.country=false
generator.java.entity-auditing.state=false
generator.java.entity-auditing.city=false
```

## Propriedades de Segurança

```properties
# Tipo de segurança para primitivas de entidades: secure, anonymous, none
generator.java.entity.security.type=secure

# Segurança por entidade (tem precedência sobre a configuração global)
generator.java.entity.account.security.type=secure
generator.java.entity.currency.security.type=anonymous
```

- `secure` — Gera `@SecureResource` nas primitivas CRUD
- `anonymous` — Gera `@AnonymousAction`
- `none` — Sem anotação de segurança

## Propriedades de Artefatos de Metadados

```properties
# Gera arquivo Swagger (OpenAPI)
generator.swagger=true

# Gera Swagger público (apenas primitivas marcadas como public)
generator.publicSwagger=true

# Gera WSDL (SOAP)
generator.wsdl=true

# Gera XSD (XML Schema)
generator.xsd=true

# Gera sd.json (metadados do serviço, usado para testes de contrato e swagger público)
generator.sd_json=true
```

## Propriedades de Customização de Entidades

```properties
# Tipo de armazenamento de campos customizados: json (recomendado) ou xml
generator.entity.custom.type=json

# Habilita dependência do service-model-custom-data
generator.java.serviceModelCustomData=true
generator.java.serviceModelCustomData.version=<versão>
```

- `json` é até 45x mais rápido que `xml` para filtros em PostgreSQL
- Entidades são customizáveis por padrão (`custom entity`), use `fixed entity` para desabilitar

## Propriedades de Priorização de Mensagens

```properties
# Controla herança de prioridade entre primitivas encadeadas
# INHERITANCE (padrão): herda prioridade da mensagem original
# ORIGINAL: mantém prioridade original de cada primitiva
generator.java.messaging.followup.priority=INHERITANCE
```

## Propriedades de Geração do POM impl

```properties
# Desabilita identação automática do pom.xml do módulo impl
generator.java.impl.pom.identation=false
```

## Propriedades de Enum JPA

```properties
# Remove anotação @Enumerated de uma enum específica na entidade JPA (requer EDL >= 8.1.0)
generator.java.enum.<enum_name>.jpa-enumerated=false
```

## Propriedades de Superclasse de Entidade

```properties
# Define classe base para entidade JPA gerada (deve ser anotada com @MappedSuperclass)
generator.java.entity.customer.superclass=br.com.senior.shared.SysBaseCustomEntity
```

## Propriedades de Campos Comentados

```properties
# Comenta campos específicos na entidade JPA (para implementar na superclasse)
generator.java.entity.customCustomer.commentedFields=field1,field2,field3
```

## Propriedades de Versões de Dependências

```properties
# Hibernate (JPA)
generator.java.hibernate.version=6.5.2

# Spring Batch Integration (importação/exportação)
generator.java.springbatchintegration.version=1.0.0

# Custom Spring OData
generator.java.customspringodata.version=1.0.3

# Customization Client
generator.java.customization.client.version=3.3.2

# HTTP Client (transferência de arquivos)
generator.java.httpclient.version=4.5.2

# SDL Tools
generator.java.sdl-tools.version=1.2.0

# Spring Aspects (auditoria)
generator.java.springaspects.version=5.0.1.RELEASE
```

## Exemplo Completo de sdl.properties

Exemplo completo do `sdl.properties` de um serviço:

```properties
generator.app.name={domain}-{service}
generator.java.baseArtifactId={domain}-{service}
generator.app.version=1.0.0

generator.java=true
generator.java.entity=true
generator.edl=true
generator.java.pdl=true
generator.postgresql=true

generator.java.serviceModel=true
generator.java.serviceModel.version=32.4.1
generator.java.messaging.version=7.4.0

generator.java.validator.strategy=bean-validation

generator.java.entity-auditing=true
generator.auditing-fields.hide=true

generator.swagger=true
generator.wsdl=true
generator.xsd=true
```
