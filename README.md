# 一句话账本 OneLineLedger

> 一个不需要打开 App 的记账工具：在 QQ 聊天框里说一句「午饭 25」，自动识别金额与类别、写入数据库，并实时返回本月余额与日均可用。

<img width="910" height="354" alt="屏幕截图 2026-12-03 202021" src="https://github.com/user-attachments/assets/2ac0b8c0-f945-4f6b-9005-e86f09c318c2" />


---

## ✨ 功能

- **一句话记账**：发送「午饭 25」即可完成记录
- **AI 智能分类**：大模型解析自然语言，自动判断消费类别；模型异常时回退规则解析，保证可用
- **实时反馈**：每笔记账后返回当日支出、本月剩余与日均可用
- **定时推送**：每日 21:30 当日小结，每周日 20:00 周报（含与上周对比）
- **多场景支持**：群聊与私聊均可使用

---

## 🏗 架构

```
QQ 用户
   │
   ▼
NapCat（OneBot 11）
   │ HTTP 上报
   ▼
Controller ──> MessageService ──> BillService ──> MySQL
                    │                 │
                    │                 └──> AiService（GLM-4-Flash）
                    │                        └─ 失败回退正则解析
                    │
                    ├──> BudgetService（统计 / 余额 / 周报）
                    └──> MessageSender ──> NapCat ──> QQ
```

---

## 🛠 技术栈

| 层 | 技术 |
|---|---|
| 语言 | Java 25 |
| 框架 | Spring Boot 3.5 / MyBatis-Plus 3.5 |
| 数据库 | MySQL 8 |
| 消息接入 | NapCat（OneBot 11 协议） |
| AI | 智谱 GLM-4-Flash |
| 构建 | Maven |

---

## 🚀 快速开始

### 1. 建库建表

```sql
CREATE DATABASE ledger DEFAULT CHARACTER SET utf8mb4;
USE ledger;

CREATE TABLE bill (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  category VARCHAR(20) NOT NULL,
  note VARCHAR(100),
  source VARCHAR(20) NOT NULL DEFAULT 'chat',
  occurred_at DATETIME NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  KEY idx_user_time (user_id, occurred_at)
);

CREATE TABLE budget (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT NOT NULL,
  month CHAR(7) NOT NULL,
  category VARCHAR(20) NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  UNIQUE KEY uk_user_month_cat (user_id, month, category)
);

CREATE TABLE goal (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT NOT NULL,
  name VARCHAR(50) NOT NULL,
  target_amount DECIMAL(10,2) NOT NULL,
  saved_amount DECIMAL(10,2) DEFAULT 0,
  target_date DATE,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### 2. 配置

在 `src/main/resources/` 下新建 `application.properties`：

```properties
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/ledger?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=你的密码

mybatis-plus.configuration.map-underscore-to-camel-case=true
mybatis-plus.configuration.log-impl=org.apache.ibatis.logging.stdout.StdOutImpl

zhipu.api.key=你的APIKey
```

> 该文件已被 `.gitignore` 忽略，请勿提交真实密钥。

### 3. 启动

```bash
mvn clean package
java -jar target/one-line-ledger-0.0.1-SNAPSHOT.jar
```

### 4. 配置 NapCat

1. 登录 QQ 小号，开启 HTTP 服务器（端口 3000）
2. 新增 HTTP 客户端，上报地址：`http://127.0.0.1:8080/qq/message`
3. 若返回 403，清空 HTTP 服务器的 Token

---

## 💬 使用示例

```
用户：午饭 25
机器人：已记 25 元 · 餐饮
       今日已花 25 元

用户：配了副眼镜 600
机器人：已记 600 元 · 购物
       今日已花 625 元
```

---

## 📁 目录结构

```
src/main/java/io/github/yang/OLL/
├── controller/   接口层，接收 NapCat 上报
├── service/      业务逻辑
│   ├── MessageService    消息调度
│   ├── BillService       解析并落库
│   ├── BudgetService     预算与统计
│   ├── AiService         大模型解析
│   └── MessageSender     统一发送
├── mapper/       MyBatis-Plus Mapper
├── entity/       数据实体
├── job/          定时任务
└── config/       配置（RestTemplate 超时）
```

---

## 🧩 设计要点

1. **分层**：Controller 只做转发，业务集中在 Service，未来接入网页或 iOS 快捷指令无需改动业务代码
2. **降级**：AI 解析异常时自动回退规则解析，保证核心功能可用
3. **单一职责**：消息发送抽离为 MessageSender，供即时回复与定时推送共用

---

## 🗺 Roadmap

- [x] 聊天记账与入库
- [x] AI 解析 + 规则兜底
- [x] 每日小结 / 周报推送
- [ ] 网页可视化（ECharts）
- [ ] 部署上线
- [ ] 一句话多笔账单
- [ ] 支付宝账单导入

---

## 📄 License

MIT

---
