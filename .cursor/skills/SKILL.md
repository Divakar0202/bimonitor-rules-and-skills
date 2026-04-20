# OpsView (BiMonitor) — Development Skills

> Reusable recipes for the main OpsView consumer application.
> This is the richest repo with 500+ Java classes across vessel, yard, truck, rail, cargo, and CHE domains.

---

## Skill 1: Add a New Auxiliary Entity

**When to use:** A new N4 entity needs to be consumed and staged.

**Steps:**
1. Create `@Embeddable` ID class in `db/auxiliary/` (or appropriate subdomain: `cargo/`, `rail/`)
2. Create `@Entity` extending `AuditEntity` in `db/auxiliary/`
3. Create `JpaRepository` in `repository/auxiliary/`
4. Create `@Service` extending `AuditEntityService<T>` in `service/auxiliary/`
5. Register N4 entity name in service constructor via `super()`
6. Map fields with `AuxiliaryMappedField` in constructor
7. Add table to `table.whitelist` in `application.properties`
8. Create Flyway DDL under `db/migration/postgresql/ddl/3.8.0/`

**Template — Auxiliary Entity:**
```java
@Entity
@Data
@Table(name = "aux_<table_name>")
@NoArgsConstructor
@EqualsAndHashCode(callSuper = false)
public class <Name>Auxiliary extends AuditEntity {
    @EmbeddedId
    private MultiTenantIdentity mtGkey;

    @Column(name = "<snake_column>")
    private <Type> <camelField>;
}
```

---

## Skill 2: Add a New OM Entity

**When to use:** 2nd-stage transformation output needs a new operational model entity.

**Steps:**
1. Create `@Embeddable` ID class in `db/om/` (or `db/om/cargo/`, `db/om/rail/`)
2. Create `@Entity` extending `BaseBiMonitorObject` + `Serializable` in `db/om/`
3. Include `@Version private Long version` for optimistic locking
4. Create `JpaRepository` in `repository/om/`
5. Create Flyway DDL: `om_<table_name>`

**Template — OM Entity:**
```java
@Entity
@Data
@Table(name = "om_<table_name>")
@NoArgsConstructor
@AllArgsConstructor
@EqualsAndHashCode(callSuper = false)
public class Om<Name> extends BaseBiMonitorObject implements Serializable {
    @EmbeddedId
    private Om<Name>Id om<Name>Id;

    @Column(name = "<snake_column>")
    private <Type> <camelField>;

    @Version
    private Long version;
}
```

---

## Skill 3: Add a 1st-Stage Transformer

**When to use:** An auxiliary entity needs lifecycle processing and/or feeds into 2nd-stage.

**Steps:**
1. Create `@Service` extending `AbstractBiMonitorObject1stStageTransformer<T>` in `service/transformer/`
2. Override `processCreate()`, `processUpdate()`, `processDelete()` as needed
3. Inject 2nd-stage transformer (`IBiMonitorObject2ndStageTransformer`)
4. Inject `IAggregateService<T>` if aggregation events should be pushed

**Template:**
```java
@Service
public class <Name>Transformer extends AbstractBiMonitorObject1stStageTransformer<<Name>Auxiliary> {

    @Autowired
    private IBiMonitorObject2ndStageTransformer om<Name>Transformer;

    @Autowired
    private IAggregateService<<Metric>EventData> <metric>AggregateService;

    @Override
    protected void processCreate(IBiMonitorTransformObject<<Name>Auxiliary> inTransformObject) {
        super.processCreate(inTransformObject);
        <Name>Auxiliary aux = inTransformObject.getBiMonitorObject();
        om<Name>Transformer.stage2Transformation(TransformOperationEnum.CREATE, aux);
    }

    @Override
    protected void processUpdate(IBiMonitorTransformObject<<Name>Auxiliary> inTransformObject) {
        super.processUpdate(inTransformObject);
    }

    @Override
    protected void processDelete(IBiMonitorTransformObject<<Name>Auxiliary> inTransformObject) {
        super.processDelete(inTransformObject);
    }
}
```

---

## Skill 4: Add a 2nd-Stage Transformer

**When to use:** OM entities need CRUD based on processed auxiliary data.

**Steps:**
1. Create `@Service` extending `AbstractBiMonitorObject2ndStageTransformer<G>` in `service/transformer/`
2. Override `create()`, `update()`, `delete()`, `snapshot()`
3. Inject OM repositories for persistence

**Template:**
```java
@Service
public class Om<Name>Transformer extends AbstractBiMonitorObject2ndStageTransformer<<Metric>Agg> {

    @Autowired
    private Om<Name>Repository om<Name>Repository;

    @Override
    protected void create(IBiMonitorObject... inObjects) {
        Om<Name> entity = buildOmEntity(inObjects);
        om<Name>Repository.save(entity);
    }

    @Override
    protected void update(IBiMonitorObject... inObjects) {
        // find, update, save
    }

    @Override
    protected void delete(IBiMonitorObject... inObjects) {
        // find and delete
    }
}
```

---

## Skill 5: Add an Aggregation-Stage Transformer

**When to use:** Metric aggregation data from Kafka needs processing and persistence.

**Steps:**
1. Create `@Service` extending `AbstractBiMonitorObjectAggStageTransformer<G>` in `service/transformer/aggregate/`
2. Override `aggData(G)` to process a single record
3. Inject OM repositories
4. Place in correct subdomain: `aggregate/cargo/`, `aggregate/rail/`, or `aggregate/`

**Template:**
```java
@Service
public class Om<Metric>Transformer extends AbstractBiMonitorObjectAggStageTransformer<<Metric>Agg> {

    @Autowired
    private Om<Name>Repository om<Name>Repository;

    @Override
    protected void aggData(<Metric>Agg inAggData) {
        // load, compute, persist
    }
}
```

---

## Skill 6: Add an Aggregation Service

**When to use:** A new aggregation type collects in-memory events and pushes to Kafka.

**Steps:**
1. Create `@Service` extending `AbstractAggregationService<T>` in `service/auxiliary/` or `service/auxiliary/stage/`
2. Define the distributed service name
3. Wire as `IAggregateService<T>` in 1st-stage transformers

**Template:**
```java
@Service
public class <Metric>AggregationService extends AbstractAggregationService<<Metric>EventData> {
    @Override
    public String getDistributedServiceName() {
        return "<metric_aggregation_name>";
    }
}
```

---

## Skill 7: Add a Snapshot Service

**When to use:** An OM table needs snapshot initialization at consumer startup.

**Steps:**
1. Create `@Service` extending `AbstractPostSnapshotInitializationService` in `service/snapshot/`
2. Override methods to build OM snapshot from aux data
3. Inject relevant repositories

**Existing examples:** `VesselStatsSnapshotService`, `YardSnapshotService`, `TruckVisitDetailsSnapshotService`

---

## Skill 8: Add a Purge Service

**When to use:** Old OM data needs scheduled cleanup.

**Steps:**
1. Create `@Service` in `service/purge/` (or `service/purge/rail/`)
2. Inject OM repository and `PurgeConfig`
3. Implement purge logic based on time thresholds from `purge.*` properties
4. Add cron property if using scheduled execution

**Existing examples:** `VesselVisitPurgeService`, `YardPurgeService`, `TrainVisitPurgeService`

---

## Skill 9: Add a REST/CSV Config Service

**When to use:** A new per-tenant config table needs CSV upload via REST.

**Steps:**
1. Create config data POJO in `db/config/`
2. Create `@Service` implementing `IRestServices` in `service/rest/`
3. Implement `getServiceName()` and `processData()`
4. Create `IRestTransformer<R>` in `service/transformer/rest/` if transformation needed
5. Service auto-registers in `RestServiceRegistry`

---

## Skill 10: Add a Flyway Migration

**Steps:**
1. Determine next sequence number in `db/migration/postgresql/ddl/3.8.0/`
2. Create SQL: `V3_8_0.{next}__<description>.sql`
3. For DML: use `dml/` or `dml-weekly/{weekday}/`
4. Use `snake_case`, prefix `aux_` or `om_` as appropriate

---

## Skill 11: Add a Spock Test

**When to use:** Testing transformer or service logic.

**Integration test** (under `bimonitor-app/src/test/groovy/integrationtest/com/navis/bimonitor/`):
```groovy
class <Name>IntegrationTest extends AbstractBaseIntegrationTest {
    @Autowired
    <Name>Service <name>Service

    def "should process <name> event"() {
        given:
            def json = getFileAsString("entity-json/<domain>/<name>.json")
            def controller = ApplicationContextHolder.getBean(MessageRecieveController)
        when:
            controller.doProcess(json)
        then:
            <name>Service != null
    }
}
```

**Unit test:**
```groovy
class <Name>TransformerTest extends Specification {
    @Shared
    <Name>Transformer transformer

    def setupSpec() {
        def mockRepo = Mock(Om<Name>Repository)
        transformer = Spy(<Name>Transformer)
        transformer.om<Name>Repository = mockRepo
    }

    def "should call processCreate on CREATE event"() {
        given:
            def identity = new MultiTenantIdentity(clientId: "n4")
            def aux = new <Name>Auxiliary(mtGkey: identity)
            def event = new QueueBusEvent(BusEventTypeEnum.INSERT, aux)
            def transformObj = BiMonitorTransformObject.builder()
                .biMonitorObject(aux).busEvent(event).build()
        when:
            transformer.transform(transformObj)
        then:
            1 * transformer.processCreate(_)
    }
}
```

---

## Skill 12: Add a New Business Domain

**When to use:** A completely new domain area (e.g., new terminal operation type).

**Steps (in order):**
1. Create aux entity + ID in `db/auxiliary/<domain>/`
2. Create OM entity + ID in `db/om/<domain>/`
3. Create agg event data in `db/agg/event/<domain>/`
4. Create repositories: `repository/auxiliary/<domain>/`, `repository/om/<domain>/`
5. Create aux service in `service/auxiliary/<domain>/`
6. Create 1st-stage transformer in `service/transformer/<domain>/`
7. Create 2nd-stage transformer in `service/transformer/`
8. Create agg-stage transformer in `service/transformer/aggregate/<domain>/`
9. Create aggregation service in `service/auxiliary/<domain>/`
10. Create snapshot service in `service/snapshot/<domain>/`
11. Create purge service in `service/purge/<domain>/`
12. Add feature flag: `bimonitor.<domain>.enabled=true`
13. Add Flyway migrations for aux + OM tables
14. Add to `table.whitelist`
15. Write Spock tests
