# Entity Data — Padrões Avançados de Entidades

## Visão Geral

Este guia cobre funcionalidades avançadas do sistema de entidades geradas pela SDL/EDL: customização de campos, internacionalização (i18n), OData, filtros de abrangência, extensão de repositórios, override de CRUD, facades, testes unitários, auditoria, UUID, sequenciais e campos readOnly.

## Customização de Entidades (Campos Dinâmicos)

### Conceito

Por padrão, toda entidade SDL é customizável (`custom entity`). Isso permite que consultores adicionem campos extras sem alterar o código-fonte.

```
custom entity produto {
    codigo: integer
    nome: string
    preco: money
}
```

Campos customizados são enviados no payload via atributo `custom`:

```json
{
    "codigo": 1,
    "nome": "Vassoura",
    "preco": 12.90,
    "custom": {
        "fabricante": "Condor",
        "cor": "Vermelha"
    }
}
```

### Entidade Não Customizável

Use `fixed entity` para impedir customização:

```
fixed entity produto {
    codigo: integer
    nome: string
}
```

### Armazenamento: JSON vs XML

Configurado via `generator.entity.custom.type` no `sdl.properties`:

- `json` (padrão, recomendado) — Até 45x mais rápido para filtros em PostgreSQL
- `xml` — Formato legado

Requer dependência `service-model-custom-data`:
```properties
generator.java.serviceModelCustomData=true
generator.java.serviceModelCustomData.version=<versão>
```

### Permissão de Campos Customizados

São geradas duas implementações de `CustomFieldPermission`:
- Profile de produção: verifica permissão no serviço de usuários
- Profile de desenvolvimento: permite tudo

Para customizar:
```java
@Primary
@Component
@Profile(SpringContext.DEV_PROFILE)
public class MyFieldPermission implements CustomFieldPermission {
    @Override
    public boolean canEdit(CustomEntity entity, String field) { ... }
    @Override
    public boolean canView(CustomEntity entity, String field) { ... }
}
```

## Internacionalização de Entidades (i18n)

### Definição na SDL

Marque campos `string` com `i18n`:

```
entity produto {
    codigo: integer
    nome: string i18n
    preco: money
}
```

### Estrutura de Dados Gerada

Campos `i18n` são movidos para uma tabela separada:

```
produto          → codigo, preco
produto_i18n     → produto_codigo, locale, nome
```

### Payload com Traduções

```json
{
    "codigo": 1,
    "nome": "Caderno de anotações",
    "preco": 100.0,
    "translations": {
        "pt-BR": { "nome": "Caderno de anotações" },
        "en-US": { "nome": "Notebook" }
    }
}
```

Para retornar todas as traduções na consulta, use `?translations=true`.

## Relacionamentos Mestre-Detalhe

### OneToOne (1:1)

```
entity phone { id: integer  number: string }
entity customer { id: integer  name: string  myPhone: phone }
```

Gera `@OneToOne` unidirecional.

### OneToMany (1:N)

```
entity customer { id: integer  name: string  myPhone: phone* }
```

Gera `@OneToMany` unidirecional. No EDL, configure o tipo:

```
relationships {
    OneToMany(addresses) { type: composition }    // mestre-detalhe (cascade)
    OneToMany(contacts) { type: aggregation }     // referência independente
}
```

## Filtros de Abrangência (Hibernate Filters)

### Definição

Use anotações Hibernate para restringir acesso a dados por contexto/usuário:

```java
@Entity
@Table(name = "customer")
@Filter(name = "userCustomer", condition = "user = :userid")
@FilterDef(name = "userCustomer", parameters = @ParamDef(name = "userid", type = "integer"))
public class CustomerEntity extends CustomEntity { ... }
```

### Ativação

Filtros devem ser ativados explicitamente na sessão:

```java
@Transactional(readOnly = true, propagation = Propagation.SUPPORTS)
public PagedResults listCompany(PageRequest pageRequest) {
    Session session = this.entityManager.unwrap(Session.class);
    session.enableFilter("userCustomer").setParameter("userid", this.userId);
    // ... executar query
}
```

### Filtros em Relacionamentos

Use `@FilterJoinTable` no atributo de relacionamento:

```java
@FilterJoinTable(name = "bannedId", condition = "id not in (:banIds)")
@OneToMany(orphanRemoval = true, cascade = CascadeType.ALL)
private List<AddressEntity> addresses;
```

## Configuração OData

### Classe de Configuração

Crie uma classe `{Entity}EntityConfig` no mesmo pacote da entidade:

```java
// Limita operações permitidas via OData
@ODataAllowedOperations({ODataOperation.CREATE, ODataOperation.READ, ODataOperation.UPDATE})
public class CustomerEntityConfig {}
```

### Ocultar Campos Sensíveis

```java
@ODataHiddenFields("accessKey")
public class CustomerEntityConfig {}
```

Campos ocultos são tratados como inexistentes pelo OData (não podem ser usados como filtros).

## Extensão de Repositórios

### Repositório Básico

Sempre estenda a interface base gerada:

```java
@Repository
public interface CustomerRepository extends CustomerBaseRepository {
}
```

### Query Methods do Spring Data

O Spring gera implementação automaticamente pela convenção de nomes:

```java
@Repository
public interface CustomerRepository extends CustomerBaseRepository {
    CustomerEntity findByAccessKey(String accessKey);
    List<CustomerEntity> findByStatusAndBranch(StatusEnum status, BranchEntity branch);
}
```

### Repositório com Queries Customizadas

Use o padrão interface Custom + implementação Impl:

```java
// Interface custom
public interface CustomerRepositoryCustom {
    CustomerEntity findNewestCustomer();
}

// Implementação
public class CustomerRepositoryImpl implements CustomerRepositoryCustom {
    @PersistenceContext
    private EntityManager entityManager;

    @Override
    public CustomerEntity findNewestCustomer() {
        TypedQuery<CustomerEntity> tq = entityManager.createQuery(
            "select c from CustomerEntity c order by id desc", CustomerEntity.class);
        tq.setMaxResults(1);
        return tq.getResultList().stream().findFirst().orElse(null);
    }
}

// Repositório final estende ambas
@Repository
public interface CustomerRepository extends CustomerBaseRepository, CustomerRepositoryCustom {
    CustomerEntity findByAccessKey(String accessKey);
}
```

### Queries com @Query (padrão CRMX)

```java
public interface BusinessFunnelStageRepository extends BusinessFunnelStageBaseRepository {
    @Query("SELECT bfs.type FROM BusinessFunnelStageEntity bfs WHERE bfs.id = :id")
    Optional<BusinessFunnelStageTypeEnum> findTypeById(@Param("id") UUID id);
}
```

## Override de CRUD

### Sobrescrevendo CrudService

Estenda a classe gerada e anote com `@Primary`:

```java
@Service
@Primary
@Transactional(propagation = Propagation.SUPPORTS)
public class CustomerCrudServiceAltImpl extends CustomerCrudServiceImpl {

    @Override
    public CustomerEntity createCustomer(CustomerEntity entity) {
        if (entity.userid > 0) {
            return super.createCustomer(entity);
        }
        throw new RuntimeException("Userid can't be negative or zero!");
    }
}
```

## Facades (APIs de Fachada)

### Conceito

Facades são um tipo especial de primitiva SDL que expõe APIs RESTful (CRUDL) sem gerar persistência. O desenvolvedor implementa a lógica.

### Definição na SDL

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

### Endpoints Gerados

- `POST .../apis/pessoa` — create
- `PUT .../apis/pessoa/{id}` — update
- `GET .../apis/pessoa/{id}` — retrieve
- `GET .../apis/pessoa` — list (com paginação)
- `DELETE .../apis/pessoa/{id}` — delete

### Implementação

```java
@Service
public class PessoaFacadeImpl implements PessoaFacade {
    @Override
    public PessoaOutput createFacadePessoa(PessoaInput toCreate) {
        // lógica de negócio
        return new PessoaOutput();
    }
    // ... demais métodos
}
```

### Versionamento

Adicione `__2` ao nome para versão 2: `pessoa__2`

### Vantagens sobre Entidades

- Não expõe a base de dados
- Mudança na entidade não quebra contrato
- Permite API Composition
- Permite versionamento

## Testes de Contrato

### Conceito

Testes de contrato validam que mudanças na SDL não quebram a API pública. Comparam metadados entre versões.

### Configuração

No `pom.xml` raiz:
```xml
<execution>
    <id>generate-sdl-test-artifacts</id>
    <phase>generate-test-sources</phase>
    <goals><goal>generate-test</goal></goals>
</execution>
```

### Execução

```bash
mvn generate-sources        # Gera sd.json
mvn generate-test-sources   # Gera classes de teste
mvn test                    # Executa testes
```

### Quebras de Contrato Detectadas

- Campos obrigatórios novos
- Campos removidos
- Alteração de tipo de campo
- Primitivas removidas
- Primitivas com data de depreciação expirada

### Mudanças Sem Quebra

- Campos opcionais adicionados
- Campo obrigatório tornado opcional
- Novas primitivas
- Nova versão de primitiva

## Auditoria

### Configuração

```properties
generator.java.entity-auditing=true
generator.java.entity-auditing.address=false   # desabilita para entidade específica
```

### Campos Gerados

```java
@CreatedBy    @Column(name = "created_by", updatable = false)    public String createdBy;
@CreatedDate  @Column(name = "created_date", updatable = false)  public Date createdDate;
@LastModifiedBy   @Column(name = "last_modified_by")             public String lastModifiedBy;
@LastModifiedDate @Column(name = "last_modified_date")           public Date lastModifiedDate;
```

### Nomes Customizados via EDL

```
auditing {
    createBy: attributeName=criadoPor columnName=criado_por
    createdDate: attributeName=dataCriacao columnName=data_criacao
    lastModifiedBy: attributeName=alteradoPor columnName=alterado_por
    lastModifiedDate: attributeName=dataAlteracao columnName=data_alteracao
}
```

## UUID como Chave Primária

### Definição na SDL

```
entity customer {
    id: uuid?
    name: string
}
```

### Código JPA Gerado

```java
@Id
@GeneratedValue(generator = "uuid2")
@GenericGenerator(name = "uuid2", strategy = "uuid2")
@Column(name = "id", updatable = false)
private java.util.UUID id;
```

O Hibernate gera o UUID automaticamente. Este é o padrão usado em todos os projetos CRMX.

## Sequencial como Chave Primária

> Não recomendado para sistemas distribuídos. Prefira UUID.

### Definição na SDL + EDL

SDL:
```
entity company { code: integer?  name: string }
```

EDL:
```
entity company {
    generateValue {
        strategy: sequence
        sequenceName: company_code_seq
        createSequence: true
        allocationSize: 1
    }
}
```

## Campos ReadOnly

### Definição na SDL

```
entity customer {
    id: uuid?
    name: string? readOnly
}
```

### Efeitos

- Não gera métodos `setter`
- Entidade JPA anotada com `updatable = false`
- Swagger/WSDL marcam como readOnly
- Formulários gerados não permitem edição

## APIs REST Geradas para Entidades

### Endpoints Padrão

| Operação | Método HTTP | URL |
|----------|-------------|-----|
| Create | POST | `/entities/{entity}` |
| Read | GET | `/entities/{entity}/{id}` |
| Update | PUT | `/entities/{entity}/{id}` |
| Patch | PATCH | `/entities/{entity}/{id}` |
| Delete | DELETE | `/entities/{entity}/{id}` |
| List | GET | `/entities/{entity}` |
| Bulk Create | POST | `/entities/{entity}/bulk` |

### Paginação

```
GET /entities/customer?size=10&offset=2
```

Retorna:
```json
{ "totalPages": 3, "totalElements": 25, "contents": [...] }
```

### Ordenação

```
GET /entities/customer?orderby=name
GET /entities/customer?orderby=userid+desc
GET /entities/customer?orderby=userid+desc,name
```

### Filtros

```
GET /entities/customer?filter=id ge 100 and id le 1000
GET /entities/customer?filter=active eq 'y' and containing(upper(name), upper('Albert'))
```

Operadores: `eq`, `ne`, `lt`, `gt`, `le`, `ge`, `is null`, `is not null`, `containing`, `upper`, `and`, `or`

### Display Fields

```
GET /entities/customer?displayfields=name,userid
```

Retorna apenas os campos especificados (mais `id` e `_discriminator`).

### Composições (Detalhe)

```
GET /entities/customer/1/addresses          # Lista endereços do customer 1
POST /entities/customer/1/addresses         # Cria endereço no customer 1
PATCH /entities/customer/1/addresses/5      # Atualiza endereço 5 do customer 1
```
