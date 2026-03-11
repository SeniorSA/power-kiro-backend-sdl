# Padrões de Implementação Java — Referência Completa

## Classe Main do Serviço

Cada serviço tem uma classe `{Domain}{Service}Server` que estende `Server`:

```java
@ServiceDescription(
    domain = BusinessConstants.DOMAIN,
    name = BusinessConstants.SERVICE,
    packages = {
        "br.com.senior",
        "br.com.senior.{domain}.{service}",
        "br.com.senior.custom.fieldcustomization.event.handler"
    }
)
public class {Domain}{Service}Server extends Server {

    protected {Domain}{Service}Server() {
        super(BusinessConstants.DOMAIN, BusinessConstants.SERVICE);
    }

    public static void main(String[] args) {
        bootstrap(new {Domain}{Service}Server());
    }

    @Override
    protected Function<Service, ServiceRunner> getServiceRunnerFactory() {
        return DomainServiceRunner::createServiceRunner;
    }
}
```

- `@ServiceDescription` define domínio, nome e pacotes escaneados
- `packages` deve incluir o pacote base e o pacote do serviço

## Anotações Padrão

Todas as classes de implementação seguem o mesmo padrão Lombok:

```java
@RequiredArgsConstructor                           // Injeção via construtor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)  // Campos private final
@Slf4j                                             // Logger
```

Além disso:
- `@HandlerImpl` — Para implementações de endpoints SDL (actions, queries, signals) e handlers de eventos
- `@Service` — Para validators de CRUD e serviços Spring

## Implementação de Actions

Actions são endpoints que modificam estado. A interface é gerada pelo SDL.

```java
@HandlerImpl
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
@Slf4j
public class DuplicateBusinessProposalImpl implements DuplicateBusinessProposal {

    BusinessProposalRepository businessProposalRepository;
    BusinessProposalItemRepository businessProposalItemRepository;
    QueryClient queryClient;
    TranslationHubApi translationHubApi;

    @Override
    public DuplicateBusinessProposalOutput duplicateBusinessProposal(
        DuplicateBusinessProposalInput request
    ) {
        UUID newProposalId = cloneBusinessProposal(request.proposalId);

        DuplicateBusinessProposalOutput output = new DuplicateBusinessProposalOutput();
        output.newProposalId = newProposalId.toString();
        return output;
    }

    // métodos privados de lógica...
}
```

Padrão:
1. Classe implementa a interface gerada (`DuplicateBusinessProposal`)
2. Anotada com `@HandlerImpl`
3. Método override recebe `{Action}Input` e retorna `{Action}Output`
4. DTOs gerados usam campos públicos (sem getters/setters)
5. Erros lançados via `ServiceException(ErrorCategory, mensagem)`

## Implementação de Queries

Queries são endpoints readonly. Mesma estrutura das actions.

```java
@HandlerImpl
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
@Slf4j
public class HealthcheckImpl implements Healthcheck {

    MultiTenantConnectionProvider multiTenantConnectionProvider;

    @Override
    public HealthcheckOutput healthcheck() {
        return new HealthcheckOutput(
            StatusHealthcheckEnum.UP,
            checkDatabaseConnection()
        );
    }
}
```

## Implementação de Signals

Signals são comunicação unidirecional assíncrona. Não retornam resposta.

```java
@HandlerImpl
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
@Slf4j
public class PublishSendOrderImpl implements PublishSendOrder {

    @Override
    public void publishSendOrder(PublishSendOrderInput request) {
        // lógica de publicação do evento
    }
}
```

## Validators de CRUD

Validators interceptam operações CRUD antes da execução. A interface é gerada quando `generateCustomValidator: true` no EDL.

```java
@Service
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
@Slf4j
public class BusinessCrudValidatorImpl implements BusinessCrudValidator {

    BusinessFunnelStageRepository businessFunnelStageRepository;
    GetCurrentBusiness getCurrentBusiness;
    ServiceContext serviceContext;

    @Override
    public void beforeCreate(BusinessEntity entity) {
        // Lógica antes de criar
        setClosingDate(entity);
    }

    @Override
    public void beforeUpdate(BusinessEntity entity) {
        // Salvar estado anterior para comparação no evento
        BusinessHistoryConstant.BUSINESS_HISTORY_MAP.put(
            serviceContext.getCurrentMessage().getContext(),
            getCurrentBusiness.getCurrentBusiness(entity.getId())
        );
        beforeCreate(entity);
    }

    @Override
    public void beforeDelete(Business.Id id) {
        log.info("Not implemented yet");
    }
}
```

Padrão:
1. Anotada com `@Service` (não `@HandlerImpl`)
2. Implementa `{Entity}CrudValidator`
3. Três métodos: `beforeCreate`, `beforeUpdate`, `beforeDelete`
4. Recebe a entidade JPA (`{Entity}Entity`) nos creates/updates
5. Pode modificar a entidade antes da persistência
6. Pode lançar `ServiceException` para bloquear a operação

### Padrão de Integração ERPx nos Validators

```java
@Override
public void beforeCreate(AccountEntity entity) {
    entity.setCode(null);                    // Limpar código (gerado pelo ERP)
    setDocumentNumber(entity);               // Formatar campos
    accountSendErpxFoundation.send(entity);  // Enviar para ERP
}
```

## Handlers de Eventos

Handlers escutam eventos de CRUD (do próprio serviço) ou eventos cross-service.

### Eventos do Próprio Serviço

```java
@HandlerImpl
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
@Slf4j
public class BusinessEventImpl implements BusinessCreated, BusinessUpdated {

    ManageBusinessHistory manageBusinessHistory;
    TranslationHubApi translationHubApi;
    ServiceContext serviceContext;

    @Override
    public void businessCreated(Business payload) {
        manageBusinessHistory.manageCreate(
            payload,
            BusinessHistoryOriginEnum.BUSINESS,
            payload.id,
            translationHubApi.getMessage(TranslationConstant.BUSINESS_CREATED_HISTORY)
        );
    }

    @Override
    public void businessUpdated(Business payload) {
        // Comparar estado anterior com atual e registrar mudanças
    }
}
```

As interfaces `BusinessCreated`, `BusinessUpdated` são geradas automaticamente pelo EDL.

### Eventos Cross-Service

Para escutar eventos de outro serviço, crie uma interface com `@SubscriptionDescription`:

```java
@SubscriptionDescription(
    domain = BusinessConstants.DOMAIN,
    service = BusinessConstants.SERVICE,
    event = BusinessConstants.BUSINESS_PROPOSAL_CREATED
)
public interface BusinessProposalCreated extends MessageHandler {
    void businessProposalCreated(BusinessProposal payload);
}
```

E implemente com `@HandlerImpl`:

```java
@HandlerImpl
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
@Slf4j
public class BusinessProposalEventImpl implements BusinessProposalCreated {

    @Override
    public void businessProposalCreated(BusinessProposal payload) {
        // Lógica ao receber evento de outro serviço
    }
}
```

## Managers

Managers encapsulam lógica de negócio reutilizável. Seguem o padrão interface + implementação.

```java
// Interface
public interface ManageBusinessHistory {
    void manageCreate(Business business, BusinessHistoryOriginEnum origin,
                      String originId, String description);
    void checkIfChanged(Business business, String oldValue, String newValue,
                        String translationKey, String newName, String newId);
}

// Implementação
@Service
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
@Slf4j
public class ManageBusinessHistoryImpl implements ManageBusinessHistory {
    // ...
}
```

## Services

Services são classes auxiliares que encapsulam operações específicas.

### Padrão GetCurrent

Busca o estado atual de uma entidade antes de uma operação:

```java
public interface GetCurrentBusiness {
    BusinessEntity getCurrentBusiness(String id);
}
```

### Padrão SendErpxFoundation

Sincroniza entidades com o ERP legado:

```java
// Interface
public interface AccountSendErpxFoundation {
    void send(AccountEntity entity);
}

// Implementação
@Service
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
@Slf4j
public class AccountSendErpxFoundationImpl implements AccountSendErpxFoundation {

    @Override
    public void send(AccountEntity entity) {
        // Lógica de envio para ERPx Foundation
    }
}
```

## Repositórios

Repositórios estendem interfaces geradas e adicionam queries customizadas:

```java
public interface BusinessFunnelStageRepository
    extends BusinessFunnelStageBaseRepository {

    @Query("SELECT bfs.type FROM BusinessFunnelStageEntity bfs WHERE bfs.id = :id")
    Optional<BusinessFunnelStageTypeEnum> findTypeById(@Param("id") UUID id);
}
```

A interface base (`{Entity}BaseRepository`) é gerada pelo EDL com métodos CRUD padrão.

## Configuração de Banco

### DatabaseConfigurationImpl

```java
@Service
public class DatabaseConfigurationImpl implements DatabaseConfiguration {
    // Configuração de datasource multi-tenant
}
```

### MigrationRouteImpl

```java
@Service
public class MigrationRouteImpl implements MigrationRoute {
    // Define o caminho das migrations Flyway
}
```

### SchemaNameProviderImpl

```java
@Service
public class SchemaNameProviderImpl implements SchemaNameProvider {
    // Provê o nome do schema baseado no tenant
}
```

## Constantes

### Padrão de Constantes de Tradução

```java
public class TranslationConstant {
    public static final String BUSINESS_CREATED_HISTORY = "business.created.history";
    public static final String BUSINESS_RESPONSIBLE_CHANGED = "business.responsible.changed";
    // ...
}
```

Usadas com `translationHubApi.getMessage(TranslationConstant.XXX)`.

### Padrão de Constantes de Contexto

```java
public class ContextCodeConstant {
    public static final String BUSINESS_PROPOSAL_CONTEXT = "businessProposal";
    // ...
}
```

## DTOs Internos

DTOs internos são usados para comunicação com sistemas externos (ERPx):

```java
public class E070emp {
    // Mapeamento para entidade do ERP legado
}
```

Não confundir com DTOs gerados pelo SDL (que ficam em `src-gen`).

## Tratamento de Erros

```java
throw new ServiceException(
    ErrorCategory.OBJECT_NOT_FOUND,
    translationHubApi.getMessage(TranslationConstant.BUSINESS_PROPOSAL_NOT_FOUND)
);

throw new ServiceException(
    ErrorCategory.BAD_REQUEST,
    translationHubApi.getMessage(TranslationConstant.ACCOUNT_TAG_NAME_INVALID)
);
```

Categorias comuns:
- `ErrorCategory.OBJECT_NOT_FOUND` — Recurso não encontrado
- `ErrorCategory.BAD_REQUEST` — Requisição inválida
- `ErrorCategory.INTERNAL_ERROR` — Erro interno

## Internacionalização (i18n)

Arquivos de tradução em `src/main/resources/translation/`:
- `{domain}_{service}_pt_BR.properties`
- `{domain}_{service}_en_US.properties`
- `{domain}_{service}_es_CO.properties`

Uso:
```java
translationHubApi.getMessage("chave.da.mensagem")
```

## Resumo: Onde Implementar Cada Coisa

| O que preciso fazer?                          | Onde implementar?                    | Anotação        |
|-----------------------------------------------|--------------------------------------|-----------------|
| Endpoint action do SDL                        | `actions/{Action}Impl.java`         | `@HandlerImpl`  |
| Endpoint query do SDL                         | `queries/{Query}Impl.java`          | `@HandlerImpl`  |
| Endpoint signal do SDL                        | `signals/{Signal}Impl.java`         | `@HandlerImpl`  |
| Validação antes de CRUD                       | `validators/{Entity}CrudValidatorImpl.java` | `@Service` |
| Reagir a evento de CRUD do próprio serviço    | `events/{Entity}EventImpl.java`     | `@HandlerImpl`  |
| Reagir a evento de outro serviço              | `events/{Event}Impl.java` + interface com `@SubscriptionDescription` | `@HandlerImpl` |
| Lógica de negócio reutilizável                | `managers/{Manager}Impl.java`       | `@Service`      |
| Serviço auxiliar                              | `services/{Service}Impl.java`       | `@Service`      |
| Sincronização com ERPx                        | `services/senderpx/{Entity}SendErpxFoundationImpl.java` | `@Service` |
| Query customizada no banco                    | `database/repositories/{Entity}Repository.java` | interface Spring Data |
| Configuração de banco                         | `database/settings/`                | `@Service`      |
