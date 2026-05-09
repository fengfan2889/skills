# Java 专用代码评审补充清单

本文档对核心检查清单进行补充，列出 Java 代码评审时的专属关注点。评审 Java 代码时，核心清单与本文档中的项目**同时适用**。项目规则优先于两份文档。

---

## J1. 空值安全与 Optional 使用

- 公共 API 一致使用 `@Nullable` / `@NotNull` 注解
- 返回 `Optional` 类型的方法绝不返回 `null`
- `Optional` 不作为参数类型使用（优先使用方法重载或拆分方法）
- `Optional.of()` 绝不传入可能为 `null` 的值（应使用 `ofNullable`）
- `Optional.get()` 仅在 `isPresent()` 检查之后或 `orElse()` 链之后调用
- 可能产生 `null` 的方法链在每一步都有保护或注解
- 返回集合/数组类型的方法用空集合代替 `null` 返回

---

## J2. 异常处理与资源管理

- catch 块不为空，除非有明确注释说明有意吞并异常
- 不使用 `catch (Exception e)` 而应捕获具体异常类型
- 受检异常不被静默吞并
- 自定义异常继承 `RuntimeException` 或合适的基类；仅当调用方需要显式处理恢复时才使用受检异常
- 实现 `AutoCloseable` 的资源使用 try-with-resources，不在 finally 中手动调用 `close()`
- `finally` 块中不抛出异常（否则会掩盖原始异常）
- 异常消息包含可操作信息（而非仅 "error occurred"）
- 堆栈跟踪不作为正常控制流的一部分记录

---

## J3. 并发与线程安全

- 共享的可变字段声明为 `volatile` 或在一致锁下访问
- 多线程访问的集合使用 `Collections.synchronized*` 包装或使用 `java.util.concurrent` 包下的类型
- `synchronized` 块不在 `this` 上使用，除非有明确文档说明需要更粗粒度的锁
- `wait()` / `notify()` 结合条件谓词和 `while` 循环正确使用
- `CompletableFuture` 链包含异常处理（`exceptionally`、`whenComplete`）
- 使用 `Executors` 创建的线程池被正确关闭
- `ThreadLocal` 变量在使用后清理，防止内存泄漏（尤其在 Web 容器中）

---

## J4. 对象生命周期与合约

- `equals()` 和 `hashCode()` 同时重写或都不重写，且彼此保持一致
- `hashCode()` 使用与 `equals()` 相同的字段
- `equals()` 实现正确处理 `null`，且满足对称性、传递性、一致性
- `compareTo()` 在实现 `Comparable` 时与 `equals()` 保持一致（或有文档说明不一致）
- `clone()` 如被重写则正确实现，否则类文档说明不支持克隆
- `toString()` 不暴露敏感信息
- 不使用 `finalize()`（或有明确理由并配合清理逻辑）

---

## J5. Stream 与集合

- Stream 操作不在 lambda 中修改外部状态（无副作用）
- 并行流仅在操作无状态、与顺序无关且计算量足够大以抵消开销时使用
- Stream 在终止操作后不被重复使用
- `Collectors.toMap()` 在键可能重复时提供合并函数
- 公共 API 返回的集合包装为不可修改（`Collections.unmodifiableList`），防止调用方修改
- 不可变集合使用 `List.of()`、`Set.of()`、`Map.of()`（而非为固定小集合使用 `Arrays.asList`）

---

## J6. 类设计与继承

- 设计用于继承的类使用 `@implSpec` 文档说明，或标记为 `final`
- 抽象类明确说明哪些方法设计为可被重写
- 构造方法不调用可被重写的方法（否则会使用未初始化的子类状态）
- 合理使用继承；除非符合"is-a"关系，否则优先使用组合而非继承
- 工具类（仅包含静态方法）包含私有构造方法防止实例化
- 单例实现使用枚举或延迟初始化配合正确同步，不使用缺乏 `volatile` 的双重检查锁

---

## J7. 性能与内存

- 循环中的字符串拼接使用 `StringBuilder`，不使用 `+`
- 日志记录前检查日志级别（如 `if (log.isDebugEnabled())`），避免构建昂贵的日志消息
- 谨慎使用反射；如必须使用，通过 `MethodHandle` 或 `Lookup` 缓存重复访问
- 无明确性能测量证明时不使用对象池（现代 GC 能高效处理短生命周期对象）
- 已知大小时预分配集合容量，避免扩容开销
- `intern()` 方法仅在经过深思熟虑且有明确理由时使用（考虑永久代/元空间影响）

---

## J8. Java 专属命名与约定

- 常量（`static final`）使用 `UPPER_SNAKE_CASE` 命名
- 包名全小写，不使用下划线
- 接口名称不以 `I` 为前缀（例如使用 `List` 而非 `IList`）
- 抽象类名称可选以 `Abstract` 为前缀或以 `Base` 为后缀
- 布尔类型的 getter 使用 `is` 前缀（而非 `get`）；根据语义使用 `has`/`can`/`should`
- 测试类名称以 `Test` 或 `Tests` 结尾，测试方法使用 `@Test` 注解

---

## J9. Java 专属文档

- 公共 API 的 Javadoc 包含 `@param`、`@return`、`@throws`
- `@Override` 注解在适用处一致使用
- `@Deprecated` 注解配合 `@deprecated` Javadoc 标签，包含迁移说明
- 序列化：`Serializable` 类声明 `serialVersionUID`，非序列化字段标记 `transient`
- `@SuppressWarnings` 包含注释说明为何抑制是安全的

---

## J10. Java 版本与语言特性

- 不使用已废弃的语言特性，除非有明确的迁移路径文档
- Switch 表达式优先于 Switch 语句，利用穷尽性检查
- Record 用于简单的数据载体（不可变、透明）—— 验证 record 使用是否合适（无复杂不变量）
- Sealed 类/接口用于穷尽性类型层次结构，列出所有允许的子类
- 文本块（`""" ... """`）用于多行字符串提升可读性时使用；验证无意外尾随空白
- `var` 仅在右侧类型显而易见时使用（仅使用菱形操作符不足以推断类型）

---

## J11. 构建与依赖（Maven/Gradle）

- 依赖使用合适的 scope（`test`、`provided`、`compile`/`implementation`）
- 无同一库的冲突版本（使用 BOM 或版本对齐）
- 插件仓库配置使用 HTTPS（不使用 HTTP）
- 敏感数据不存在于 `pom.xml` / `build.gradle` 文件中
- Java 版本 source/target 兼容性与部署环境对齐