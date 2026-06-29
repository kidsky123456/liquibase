 

### 1\. 数据库迁移概述

#### 1.1 什么是数据库迁移

数据库迁移（Database Migration）是指对数据库结构进行 版本控制 的过程，它允许开发团队跟踪数据库模式的变更，并确保在不同环境（开发、测试、生产）中数据库结构的一致性。

#### 1.2 为什么需要数据库迁移

在传统的软件开发中，数据库变更通常通过手动执行SQL脚本完成，这种方式存在诸多问题：

*   **版本不一致**：不同环境的数据库结构可能不一致
    
*   **协作困难**：多人开发时容易产生冲突
    
*   **回滚复杂**：出现问题时难以快速回滚到之前的版本
    
*   **缺乏历史记录**：无法追踪数据库结构的变更历史
    

#### 1.3 Liquibase 简介

Liquibase 是一个开源的数据库迁移工具，它通过 changelog 文件来管理数据库的变更，支持多种格式（ XML 、JSON、YAML、SQL）的变更定义，能够与多种数据库系统协同工作。

**主要特性：**

*   支持多种数据库（MySQL、PostgreSQL、Oracle等）
    
*   多种变更定义格式
    
*   回滚支持
    
*   与Spring Boot无缝集成
    
*   丰富的变更类型支持
    

### 2\. Spring Boot 集成 Liquibase

#### 2.1 添加依赖

首先，在 `pom.xml` 中添加 Liquibase 依赖：

xml

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    
    <dependency>
        <groupId>org.liquibase</groupId>
        <artifactId>liquibase-core</artifactId>
    </dependency>
    
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>

#### 2.2 配置 数据库连接

在 `application.yml` 中配置数据库连接和 Liquibase：

yaml

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/liquibase\_demo
    username: root
    password: password
    driver-class-name: com.mysql.cj.jdbc.Driver
  
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL8Dialect
        format\_sql: true

# Liquibase 配置
liquibase:
  change-log: classpath:db/changelog/db.changelog-master.yaml
  enabled: true
  drop-first: false
  contexts: dev
  default-schema: liquibase\_demo

#### 2.3 创建主变更 日志文件

在 `src/main/resources/db/changelog` 目录下创建主变更日志文件 `db.changelog-master.yaml`：

yaml

databaseChangeLog:
  - includeAll:
      path: db/changelog/changes/
  - include:
      file: db/changelog/changes/001-initial-schema.yaml
  - include:
      file: db/changelog/changes/002-add-user-email.yaml
  - include:
      file: db/changelog/changes/003-create-order-table.yaml

### 3\. Liquibase 变更集详解

#### 3.1 变更集结构

每个变更集（changeset）包含以下主要元素：

*   **id**: 变更集的唯一标识符
    
*   **author**: 作者信息
    
*   **changes**: 具体的变更操作
    
*   **preConditions**: 执行前提条件
    
*   **rollback**: 回滚操作定义
    

#### 3.2 创建初始数据库结构

创建第一个变更文件 `001-initial-schema.yaml`：

yaml

databaseChangeLog:
  - changeSet:
      id: 001-1
      author: developer
      comment: Create user table
      changes:
        - createTable:
            tableName: user
            columns:
              - column:
                  name: id
                  type: bigint
                  autoIncrement: true
                  constraints:
                    primaryKey: true
                    nullable: false
              - column:
                  name: username
                  type: varchar(50)
                  constraints:
                    nullable: false
                    unique: true
              - column:
                  name: password
                  type: varchar(100)
                  constraints:
                    nullable: false
              - column:
                  name: created\_at
                  type: timestamp
                  defaultValueComputed: CURRENT\_TIMESTAMP
              - column:
                  name: updated\_at
                  type: timestamp
                  defaultValueComputed: CURRENT\_TIMESTAMP

  - changeSet:
      id: 001-2
      author: developer
      comment: Create index on username
      changes:
        - createIndex:
            tableName: user
            indexName: idx\_user\_username
            columns:
              - column:
                  name: username
                  direction: ASC

  - changeSet:
      id: 001-3
      author: developer
      comment: Insert initial admin user
      changes:
        - insert:
            tableName: user
            columns:
              - column:
                  name: username
                  value: admin
              - column:
                  name: password
                  value: $2a$10$xyz123

#### 3.3 添加新字段

创建 `002-add-user-email.yaml` 添加邮箱字段：

yaml

databaseChangeLog:
  - changeSet:
      id: 002-1
      author: developer
      comment: Add email column to user table
      changes:
        - addColumn:
            tableName: user
            columns:
              - column:
                  name: email
                  type: varchar(100)
                  constraints:
                    nullable: true
        - addNotNullConstraint:
            tableName: user
            columnName: email
            defaultNullValue: "no-email@example.com"

  - changeSet:
      id: 002-2
      author: developer
      comment: Create unique index on email
      changes:
        - createIndex:
            tableName: user
            indexName: idx\_user\_email
            columns:
              - column:
                  name: email
                  direction: ASC
            unique: true

#### 3.4 创建关联表

创建 `003-create-order-table.yaml` 定义订单表：

yaml

databaseChangeLog:
  - changeSet:
      id: 003-1
      author: developer
      comment: Create order table
      changes:
        - createTable:
            tableName: orders
            columns:
              - column:
                  name: id
                  type: bigint
                  autoIncrement: true
                  constraints:
                    primaryKey: true
                    nullable: false
              - column:
                  name: user\_id
                  type: bigint
                  constraints:
                    nullable: false
                    foreignKeyName: fk\_order\_user
                    references: user(id)
              - column:
                  name: order\_number
                  type: varchar(50)
                  constraints:
                    nullable: false
                    unique: true
              - column:
                  name: total\_amount
                  type: decimal(10,2)
                  constraints:
                    nullable: false
              - column:
                  name: status
                  type: varchar(20)
                  constraints:
                    nullable: false
              - column:
                  name: created\_at
                  type: timestamp
                  defaultValueComputed: CURRENT\_TIMESTAMP
              - column:
                  name: updated\_at
                  type: timestamp
                  defaultValueComputed: CURRENT\_TIMESTAMP

  - changeSet:
      id: 003-2
      author: developer
      comment: Add order status constraint
      changes:
        - addLookupTable:
            existingTableName: orders
            existingColumnName: status
            newTableName: order\_status
            newColumnName: status\_name
            constraintName: fk\_order\_status

  - changeSet:
      id: 003-3
      author: developer
      comment: Insert default order statuses
      changes:
        - insert:
            tableName: order\_status
            columns:
              - column:
                  name: status\_name
                  value: PENDING
        - insert:
            tableName: order\_status
            columns:
              - column:
                  name: status\_name
                  value: CONFIRMED
        - insert:
            tableName: order\_status
            columns:
              - column:
                  name: status\_name
                  value: SHIPPED
        - insert:
            tableName: order\_status
            columns:
              - column:
                  name: status\_name
                  value: DELIVERED
        - insert:
            tableName: order\_status
            columns:
              - column:
                  name: status\_name
                  value: CANCELLED

### 4\. 高级特性与最佳实践

#### 4.1 使用预条件

预条件可以确保变更集只在特定条件下执行：

yaml

databaseChangeLog:
  - changeSet:
      id: 004-1
      author: developer
      changes:
        - preConditions:
            - onFail: MARK\_RAN
            - not:
                - tableExists:
                    tableName: audit\_log
        - createTable:
            tableName: audit\_log
            columns:
              - column:
                  name: id
                  type: bigint
                  autoIncrement: true
                  constraints:
                    primaryKey: true
              - column:
                  name: action
                  type: varchar(100)
              - column:
                  name: user\_id
                  type: bigint
              - column:
                  name: timestamp
                  type: timestamp

#### 4.2 数据迁移

除了结构变更，Liquibase 也支持数据迁移：

yaml

databaseChangeLog:
  - changeSet:
      id: 005-1
      author: developer
      comment: Migrate user roles
      changes:
        - createTable:
            tableName: user\_role
            columns:
              - column:
                  name: id
                  type: bigint
                  autoIncrement: true
              - column:
                  name: user\_id
                  type: bigint
              - column:
                  name: role\_name
                  type: varchar(50)

        - loadData:
            tableName: user\_role
            file: db/data/user\_roles.csv
            separator: ","

#### 4.3 回滚策略

为每个变更集定义回滚操作：

yaml

databaseChangeLog:
  - changeSet:
      id: 006-1
      author: developer
      changes:
        - addColumn:
            tableName: user
            columns:
              - column:
                  name: phone\_number
                  type: varchar(20)
      rollback:
        - dropColumn:
            tableName: user
            columnName: phone\_number

  - changeSet:
      id: 006-2
      author: developer
      changes:
        - sql:
            sql: "UPDATE user SET status = 'ACTIVE' WHERE status IS NULL"
      rollback:
        - sql:
            sql: "UPDATE user SET status = NULL WHERE status = 'ACTIVE'"

#### 4.4 多环境配置

针对不同环境使用不同的配置：

yaml

\# application-dev.yml
liquibase:
  contexts: dev
  change-log: classpath:db/changelog/db.changelog-master.yaml
  default-schema: liquibase\_demo\_dev

# application-test.yml
liquibase:
  contexts: test
  change-log: classpath:db/changelog/db.changelog-master.yaml
  default-schema: liquibase\_demo\_test

# application-prod.yml
liquibase:
  contexts: prod
  change-log: classpath:db/changelog/db.changelog-master.yaml
  default-schema: liquibase\_demo\_prod
  rollback-on-error: true

### 5\. 与 JPA 实体类 结合

#### 5.1 创建实体类

创建对应的 JPA 实体类：

java

@Entity
@Table(name = "user")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "username", unique = true, nullable = false, length = 50)
    private String username;
    
    @Column(name = "password", nullable = false, length = 100)
    private String password;
    
    @Column(name = "email", unique = true, length = 100)
    private String email;
    
    @Column(name = "created\_at")
    private LocalDateTime createdAt;
    
    @Column(name = "updated\_at")
    private LocalDateTime updatedAt;
    
    @OneToMany(mappedBy = "user")
    private List<Order> orders;
    
    // 构造方法、getter、setter 省略
}

@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "order\_number", unique = true, nullable = false, length = 50)
    private String orderNumber;
    
    @Column(name = "total\_amount", nullable = false, precision = 10, scale = 2)
    private BigDecimal totalAmount;
    
    @Column(name = "status", nullable = false, length = 20)
    private String status;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user\_id")
    private User user;
    
    @Column(name = "created\_at")
    private LocalDateTime createdAt;
    
    @Column(name = "updated\_at")
    private LocalDateTime updatedAt;
    
    // 构造方法、getter、setter 省略
}

#### 5.2 Repository 接口

创建数据访问接口：

java

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
    Optional<User> findByEmail(String email);
    boolean existsByUsername(String username);
    boolean existsByEmail(String email);
}

@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByUser(User user);
    List<Order> findByStatus(String status);
    Optional<Order> findByOrderNumber(String orderNumber);
}

### 6\. 高级配置与自定义

#### 6.1 自定义 Liquibase 配置

创建自定义配置类：

java

@Configuration
public class LiquibaseConfig {
    
    @Bean
    public SpringLiquibase liquibase(DataSource dataSource,
                                   LiquibaseProperties properties) {
        SpringLiquibase liquibase = new SpringLiquibase();
        liquibase.setDataSource(dataSource);
        liquibase.setChangeLog(properties.getChangeLog());
        liquibase.setContexts(properties.getContexts());
        liquibase.setDefaultSchema(properties.getDefaultSchema());
        liquibase.setDropFirst(properties.isDropFirst());
        liquibase.setShouldRun(properties.isEnabled());
        
        // 自定义参数
        liquibase.setChangeLogParameters(buildChangeLogParameters());
        
        return liquibase;
    }
    
    private Map<String, String> buildChangeLogParameters() {
        Map<String, String> parameters = new HashMap<>();
        parameters.put("application.name", "Liquibase Demo");
        parameters.put("environment", getCurrentEnvironment());
        return parameters;
    }
    
    private String getCurrentEnvironment() {
        // 获取当前环境逻辑
        return "dev";
    }
}

#### 6.2 自定义变更日志参数

在变更日志中使用参数：

yaml

databaseChangeLog:
  - property:
      name: application.name
      value: ${application.name}
      dbms: mysql
  
  - changeSet:
      id: 007-1
      author: developer
      changes:
        - sql:
            sql: "INSERT INTO application\_info (name, version) VALUES ('${application.name}', '1.0.0')"

#### 6.3 监听器与钩子

创建自定义监听器：

java

@Component
public class LiquibaseEventListener {
    
    private static final Logger logger = LoggerFactory.getLogger(LiquibaseEventListener.class);
    
    @EventListener
    public void handleLiquibaseEvent(LiquibaseMigrationEvent event) {
        logger.info("Liquibase migration started: {}", event.getChangeLog());
    }
    
    @EventListener
    public void handleLiquibaseSuccessEvent(LiquibaseMigrationSuccessEvent event) {
        logger.info("Liquibase migration completed successfully");
        logMigrationSummary(event);
    }
    
    @EventListener
    public void handleLiquibaseErrorEvent(LiquibaseMigrationErrorEvent event) {
        logger.error("Liquibase migration failed", event.getException());
    }
    
    private void logMigrationSummary(LiquibaseMigrationSuccessEvent event) {
        // 记录迁移摘要信息
        logger.info("Migration summary: {} changesets applied", 
                   event.getChangeSetsExecuted().size());
    }
}

### 7\. 实战案例：完整的用户管理系统

#### 7.1 业务需求

构建一个完整的用户管理系统，包含：

*   用户注册、登录
    
*   角色管理
    
*   权限控制
    
*   操作日志
    

#### 7.2 数据库设计变更

创建完整的数据库结构：

yaml

\# db/changelog/changes/010-complete-schema.yaml
databaseChangeLog:
  - changeSet:
      id: 010-1
      author: developer
      comment: Create role table
      changes:
        - createTable:
            tableName: role
            columns:
              - column:
                  name: id
                  type: bigint
                  autoIncrement: true
                  constraints:
                    primaryKey: true
              - column:
                  name: name
                  type: varchar(50)
                  constraints:
                    unique: true
                    nullable: false
              - column:
                  name: description
                  type: varchar(200)

  - changeSet:
      id: 010-2
      author: developer
      comment: Create user\_role relation table
      changes:
        - createTable:
            tableName: user\_role
            columns:
              - column:
                  name: user\_id
                  type: bigint
                  constraints:
                    nullable: false
                    foreignKeyName: fk\_user\_role\_user
                    references: user(id)
              - column:
                  name: role\_id
                  type: bigint
                  constraints:
                    nullable: false
                    foreignKeyName: fk\_user\_role\_role
                    references: role(id)
            constraints:
              primaryKey:
                columnNames: user\_id, role\_id

  - changeSet:
      id: 010-3
      author: developer
      comment: Create permission table
      changes:
        - createTable:
            tableName: permission
            columns:
              - column:
                  name: id
                  type: bigint
                  autoIncrement: true
              - column:
                  name: name
                  type: varchar(100)
                  constraints:
                    unique: true
              - column:
                  name: resource
                  type: varchar(100)
              - column:
                  name: action
                  type: varchar(50)

  - changeSet:
      id: 010-4
      author: developer
      comment: Create role\_permission relation table
      changes:
        - createTable:
            tableName: role\_permission
            columns:
              - column:
                  name: role\_id
                  type: bigint
              - column:
                  name: permission\_id
                  type: bigint
            constraints:
              primaryKey:
                columnNames: role\_id, permission\_id
              foreignKey:
                - constraintName: fk\_role\_permission\_role
                  baseTableName: role\_permission
                  baseColumnNames: role\_id
                  referencedTableName: role
                  referencedColumnNames: id
                - constraintName: fk\_role\_permission\_permission
                  baseTableName: role\_permission
                  baseColumnNames: permission\_id
                  referencedTableName: permission
                  referencedColumnNames: id

  - changeSet:
      id: 010-5
      author: developer
      comment: Insert default data
      changes:
        - insert:
            tableName: role
            columns:
              - column:
                  name: name
                  value: ROLE\_ADMIN
              - column:
                  name: description
                  value: Administrator role
        - insert:
            tableName: role
            columns:
              - column:
                  name: name
                  value: ROLE\_USER
              - column:
                  name: description
                  value: Regular user role

        - insert:
            tableName: permission
            columns:
              - column:
                  name: name
                  value: USER\_READ
              - column:
                  name: resource
                  value: USER
              - column:
                  name: action
                  value: READ
        - insert:
            tableName: permission
            columns:
              - column:
                  name: name
                  value: USER\_WRITE
              - column:
                  name: resource
                  value: USER
              - column:
                  name: action
                  value: WRITE

        - insert:
            tableName: role\_permission
            columns:
              - column:
                  name: role\_id
                  value: 1
              - column:
                  name: permission\_id
                  value: 1
        - insert:
            tableName: role\_permission
            columns:
              - column:
                  name: role\_id
                  value: 1
              - column:
                  name: permission\_id
                  value: 2

#### 7.3 业务逻辑实现

创建相应的服务和控制器：

java

@Service
@Transactional
public class UserService {
    
    private final UserRepository userRepository;
    private final RoleRepository roleRepository;
    
    public UserService(UserRepository userRepository, RoleRepository roleRepository) {
        this.userRepository = userRepository;
        this.roleRepository = roleRepository;
    }
    
    public User createUser(UserCreateRequest request) {
        if (userRepository.existsByUsername(request.getUsername())) {
            throw new RuntimeException("Username already exists");
        }
        
        if (userRepository.existsByEmail(request.getEmail())) {
            throw new RuntimeException("Email already exists");
        }
        
        User user = new User();
        user.setUsername(request.getUsername());
        user.setPassword(passwordEncoder.encode(request.getPassword()));
        user.setEmail(request.getEmail());
        user.setCreatedAt(LocalDateTime.now());
        user.setUpdatedAt(LocalDateTime.now());
        
        // 分配默认角色
        Role userRole = roleRepository.findByName("ROLE\_USER")
            .orElseThrow(() -> new RuntimeException("Default role not found"));
        user.getRoles().add(userRole);
        
        return userRepository.save(user);
    }
    
    public User updateUser(Long userId, UserUpdateRequest request) {
        User user = userRepository.findById(userId)
            .orElseThrow(() -> new RuntimeException("User not found"));
        
        if (request.getEmail() != null && 
            !request.getEmail().equals(user.getEmail()) &&
            userRepository.existsByEmail(request.getEmail())) {
            throw new RuntimeException("Email already exists");
        }
        
        if (request.getEmail() != null) {
            user.setEmail(request.getEmail());
        }
        
        user.setUpdatedAt(LocalDateTime.now());
        return userRepository.save(user);
    }
    
    @Transactional(readOnly = true)
    public Page<User> getUsers(Pageable pageable) {
        return userRepository.findAll(pageable);
    }
}

@RestController
@RequestMapping("/api/users")
public class UserController {
    
    private final UserService userService;
    
    public UserController(UserService userService) {
        this.userService = userService;
    }
    
    @PostMapping
    public ResponseEntity<User> createUser(@Valid @RequestBody UserCreateRequest request) {
        User user = userService.createUser(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(user);
    }
    
    @PutMapping("/{userId}")
    public ResponseEntity<User> updateUser(@PathVariable Long userId,
                                         @Valid @RequestBody UserUpdateRequest request) {
        User user = userService.updateUser(userId, request);
        return ResponseEntity.ok(user);
    }
    
    @GetMapping
    public ResponseEntity<Page<User>> getUsers(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size) {
        Pageable pageable = PageRequest.of(page, size, Sort.by("username"));
        Page<User> users = userService.getUsers(pageable);
        return ResponseEntity.ok(users);
    }
}

### 8\. 测试策略

#### 8.1 单元测试

java

@DataJpaTest
@TestPropertySource(properties = {
    "spring.liquibase.enabled=false"
})
class UserRepositoryTest {
    
    @Autowired
    private TestEntityManager entityManager;
    
    @Autowired
    private UserRepository userRepository;
    
    @Test
    void whenFindByUsername\_thenReturnUser() {
        // given
        User user = new User();
        user.setUsername("testuser");
        user.setPassword("password");
        user.setEmail("test@example.com");
        entityManager.persist(user);
        entityManager.flush();
        
        // when
        Optional<User> found = userRepository.findByUsername(user.getUsername());
        
        // then
        assertThat(found).isPresent();
        assertThat(found.get().getUsername()).isEqualTo(user.getUsername());
    }
}

#### 8.2 集成测试

java

@SpringBootTest
@Testcontainers
class UserServiceIntegrationTest {
    
    @Container
    static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
        .withDatabaseName("testdb")
        .withUsername("test")
        .withPassword("test");
    
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", mysql::getJdbcUrl);
        registry.add("spring.datasource.username", mysql::getUsername);
        registry.add("spring.datasource.password", mysql::getPassword);
    }
    
    @Autowired
    private UserService userService;
    
    @Autowired
    private UserRepository userRepository;
    
    @Test
    void whenCreateUser\_thenUserIsPersisted() {
        // given
        UserCreateRequest request = new UserCreateRequest();
        request.setUsername("integrationuser");
        request.setPassword("password");
        request.setEmail("integration@example.com");
        
        // when
        User user = userService.createUser(request);
        
        // then
        assertThat(user.getId()).isNotNull();
        assertThat(userRepository.findByUsername("integrationuser")).isPresent();
    }
}

### 9\. 部署与运维

#### 9.1 生产环境配置

yaml

\# application-prod.yml
spring:
  datasource:
    url: jdbc:mysql://${DB\_HOST:localhost}:${DB\_PORT:3306}/${DB\_NAME:liquibase\_demo}
    username: ${DB\_USERNAME:app\_user}
    password: ${DB\_PASSWORD:secure\_password}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000

liquibase:
  change-log: classpath:db/changelog/db.changelog-master.yaml
  contexts: prod
  default-schema: ${DB\_NAME:liquibase\_demo}
  rollback-on-error: true
  test-rollback-on-update: false

#### 9.2 健康检查

java

@Component
public class LiquibaseHealthIndicator implements HealthIndicator {
    
    private final SpringLiquibase liquibase;
    private final DataSource dataSource;
    
    public LiquibaseHealthIndicator(SpringLiquibase liquibase, DataSource dataSource) {
        this.liquibase = liquibase;
        this.dataSource = dataSource;
    }
    
    @Override
    public Health health() {
        try {
            Database database = DatabaseFactory.getInstance()
                .findCorrectDatabaseImplementation(new JdbcConnection(dataSource.getConnection()));
            
            Liquibase liquibaseInstance = new Liquibase(
                this.liquibase.getChangeLog(), 
                this.liquibase.getResourceAccessor(), 
                database
            );
            
            // 检查是否有待执行的变更集
            List<ChangeSet> pendingChangeSets = liquibaseInstance.listUnrunChangeSets(
                this.liquibase.getContexts()
            );
            
            if (pendingChangeSets.isEmpty()) {
                return Health.up()
                    .withDetail("status", "Database is up to date")
                    .build();
            } else {
                return Health.up()
                    .withDetail("status", "Database has pending changes")
                    .withDetail("pendingChanges", pendingChangeSets.size())
                    .build();
            }
        } catch (Exception e) {
            return Health.down(e)
                .withDetail("error", "Unable to check database migration status")
                .build();
        }
    }
}

### 10\. 常见问题与解决方案

#### 10.1 变更集冲突

**问题**: 多人开发时变更集 ID 冲突  
**解决方案**: 使用命名规范

yaml

\# 变更集 ID 命名规范
# {项目缩写}-{日期}-{序号}-{描述}
- changeSet:
    id: proj-20231201-001-create-user-table
    author: developer1

- changeSet:
    id: proj-20231201-002-add-user-email
    author: developer2

#### 10.2 数据库特定语法

**问题**: 不同数据库语法差异  
**解决方案**: 使用数据库特定变更集

yaml

databaseChangeLog:
  - changeSet:
      id: 011-1
      author: developer
      changes:
        - addColumn:
            tableName: user
            columns:
              - column:
                  name: metadata
                  type: json
                  constraints:
                    nullable: true
        - addColumn:
            tableName: user
            columns:
              - column:
                  name: metadata
                  type: clob
                  constraints:
                    nullable: true
            dbms: h2,oracle

#### 10.3 性能优化

**问题**: 大量数据迁移性能问题  
**解决方案**: 分批处理

yaml

databaseChangeLog:
  - changeSet:
      id: 012-1
      author: developer
      changes:
        - customChange:
            class: com.example.BatchDataMigration
            parameters:
              batchSize: 1000
              sourceTable: old\_users
              targetTable: users

### 总结

Liquibase 是一个强大的数据库迁移工具，与 Spring Boot 的集成使得数据库版本控制变得简单而高效。通过本文的详细介绍，您应该能够：

1.  理解数据库迁移的重要性和 Liquibase 的基本概念
    
2.  在 Spring Boot 项目中正确配置和使用 Liquibase
    
3.  编写和管理复杂的数据库变更集
    
4.  实现多环境下的数据库迁移策略
    
5.  处理常见的数据库迁移问题

本文转自 <https://youmoxiang.blog.csdn.net/article/details/154967229>，如有侵权，请联系删除。