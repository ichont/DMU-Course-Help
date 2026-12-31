# 《Spark大数据技术与应用》期末考试复习范围与重点

> **课程编号**：1713020840.01　|　**考核方式**：开卷（2 学时）　|　**允许携带用品**：笔、课件

---

## 一、试卷结构与题型分值（满分 100 分）

| 题型 | 题量 | 分值 | 
| --- | :---: | :---: | 
| 一、判断题 | 5 题 | 每题 2 分，共 10 分 | 
| 二、单项选择题 | 15 题 | 每题 1 分，共 15 分 | 
| 三、简答题 | 4 题 | 第 1–3 题各 10 分，第 4 题 15 分，共 45 分 | 
| 四、程序理解题 | 2 题 | 每题 15 分，共 30 分 | 

---

## 二、复习重点

### 第 1 章 大数据技术概述（1.1–1.2，基础概念）
- 大数据的 **4V 特性**（Volume、Variety、Velocity、Value）及其核心含义。
- 大数据关键技术的处理分层流程与常见计算模式（批处理、流计算、图计算、查询分析）及代表框架。
- Google 三驾马车与 **Hadoop 生态核心组件**（HDFS、MapReduce、YARN）的各自职责及 HDFS 基本默认特性（数据块大小与副本数）。

### 第 2 章 Spark 的设计与运行原理（2.1–2.4，重点）
- Spark 相比传统 Hadoop MapReduce 运行更快的主要原因与核心特点。
- **Spark 生态系统**主要核心组件（Spark Core、Spark SQL、Spark Streaming / Structured Streaming、MLlib、GraphX）及各自适用场景。
- **Spark 运行架构**核心角色（Driver、Cluster Manager、Worker Node、Executor）职责与作业基本运行流程。
- **Application / Job / Stage / Task** 的层次关系、**宽依赖与窄依赖**的区别及 Stage 的划分依据（DAGScheduler 与 TaskScheduler 分工）。

### 第 3–4 章 大数据与 Spark 环境搭建及使用方法（3.2、4.3–4.6，基础理解）
- Hadoop 三种安装模式（单机、伪分布式、分布式）的区别，以及 `hdfs namenode -format` 的使用注意事项。
- Spark 本地运行模式参数（`local`、`local[K]`、`local[*]`）及 `pyspark` 默认运行模式。
- 使用 `spark-submit` 提交 PySpark 独立应用程序的特点（无需编译打包）。
- **Spark on YARN** 中 `Client` 与 `Cluster` 两种部署模式的对比（Driver 运行位置、日志查看、稳定性、适用场景）。

### 第 5 章 RDD 编程（5.1–5.4，核心重点，含程序理解题）
- **惰性求值机制**与**血缘关系（Lineage）**容错原理。
- RDD **持久化**：`persist()` / `cache()` 的作用及 `MEMORY_ONLY` 与 `MEMORY_AND_DISK` 存储级别的区别。
- RDD **分区**的两个主要作用及 Standalone/YARN 下的默认分区数规则。
- 常用 **转换算子**（`map`、`flatMap`、`filter`、`distinct`、`union`、`intersection`、`groupByKey`、`reduceByKey`、`mapValues` 等）与 **行动算子**（`count`、`collect`、`take`、`countByKey`、`foreach`、`saveAsTextFile` 等）的功能与区别。
- `reduceByKey` 与 `groupByKey` 的底层执行与性能差异。
- **综合案例（重点）**：理解 **5.4.1 分组求 TOP 值** 类程序的完整转换步骤、能读懂每一步的数据形态变化、能根据样例数据追踪输出结果并说明需求变更时的修改思路。

### 第 6 章 Spark SQL（6.1–6.5，核心重点，含程序理解题）
- Spark SQL 的四大主要特点，以及从 Shark 到 **Catalyst** 查询优化器的演进思路。
- 统一入口对象 **`SparkSession`** 与默认列式存储数据源 **Parquet**。
- **DataFrame 与 RDD 的异同**。
- DataFrame **两种常用创建方式**：反射机制推断 RDD 模式（`Row`） vs 编程方式定义模式（`StructType` / `StructField`）及其适用场景。
- DataFrame 常用基础操作：
  - **DSL 风格**：`printSchema()`、`show()`、`filter()` / `where()`、`select()`（含列运算与别名）、`orderBy()` 等；
  - **SQL 风格**：注册临时视图（`createTempView` 与 `createOrReplaceTempView` 的区别及必要性）与 `spark.sql(...)`。
- 能够阅读 3–4 步的 PySpark DataFrame / SQL 查询程序，理解关键语句、写出 `show()` 结果表并能口述 DSL 与 SQL 两种风格的互转思路。

### 第 7 章 Spark Streaming（7.1–7.5，重点，含典型代码问答）
- 流数据的主要特征及流计算处理流程的三个核心阶段。
- **微批（小批量）处理原理**，以及 **DStream 与 RDD** 之间的内部关系。
- Spark Streaming 与 **Storm** 的主要差异（延迟、容错、批流一体）及统一 Spark 架构替代“Hadoop+Storm”的原因。
- Spark Streaming 程序编写的 **5 个基本步骤**、**Receiver** 的作用及本地测试常设为 `local[2]` 的原因。
- `StreamingContext` 批次间隔设置及常用基本输入源（套接字流、RDD 队列流等）。
- **无状态转换**与**有状态转换**的区别（如 `updateStateByKey` 与常规算子）。
- **滑动窗口操作**（如 `reduceByKeyAndWindow`）：批次间隔、窗口长度、滑动间隔的含义、彼此的时间约束条件及窗口滚动计算过程。

