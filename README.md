# 个人 GitHub 收藏（产品提效与建模工具为主）

> 定位：资深物流 B 端产品经理，具备网络货运、三方/四方物流、出口运输系统经验，业务方案可独立设计。
> 这里不收对标业务系统（TMS/OMS/WMS 成品），只收藏直接服务于产品工作的工具、建模方法与可复用组件。
> 清单仓库 + 对应仓库已 Star。star 数为 2026-12-28 读取。

## 一、原型 / Mock 数据（配接口原型、演示用）

| 仓库 | 语言 | ⭐ Star | 用途 |
|---|---|---|---|
| [nuysoft/Mock](https://github.com/nuysoft/Mock) | JavaScript | 19536 | 模拟数据生成器，按规则批量造运单、订单、地址、费用等演示数据，原型联调和 Demo 可直接用。 |

## 二、领域模型 / 表结构设计（需求建模、ER 图）

| 仓库 | 语言 | ⭐ Star | 用途 |
|---|---|---|---|
| [dineug/erd-editor](https://github.com/dineug/erd-editor) | TypeScript | 1776 | 浏览器/IDE 内画 ERD，支持导入 SQL/DBML、导出 DDL，梳理订单、运单、费用、主数据之间的实体关系。 |
| [royalbhati/sqltoerdiagram](https://github.com/royalbhati/sqltoerdiagram) | HTML | 737 | 粘贴建表语句直接生成交互式 ER 图，纯浏览器本地运行，适合快速把现有表结构转成关系图。 |
| [KarnerTh/mermerd](https://github.com/KarnerTh/mermerd) | Go | 621 | 从现有数据库表生成 Mermaid ERD，文档里直接嵌入表关系。 |
| [sujeet-agrahari/awesome-database-design](https://github.com/sujeet-agrahari/awesome-database-design) | — | 857 | 数据库 schema 设计的资料与方法汇总，用于校核建模规范、范式与命名。 |

## 三、地址解析（数据治理 / 主数据清洗备用组件）

| 仓库 | 语言 | ⭐ Star | 用途 |
|---|---|---|---|
| [openvenues/libpostal](https://github.com/openvenues/libpostal) | C | 4942 | 全球地址解析与标准化库，出口物流目的地址、目的港/国家归一化可参考其字段拆分思路。 |
| [ldwonday/zh-address-parse](https://github.com/ldwonday/zh-address-parse) | JavaScript | 832 | 中国大陆地址智能解析，省市区/详址/姓名电话拆分，国内段地址数据治理备用。 |

## 四、建模方法参考（仅方法，非成品系统）

| 仓库 | 语言 | ⭐ Star | 用途 |
|---|---|---|---|
| [dddplus/dddplus-demo](https://github.com/dddplus/dddplus-demo) | Java | 337 | DDD 订单履约中台示例，只参考其领域划分、聚合边界与状态设计思路，业务流程仍以自身系统为准。 |

## 说明

- 成品 TMS/OMS/WMS/货代 ERP 未纳入收藏，业务方案独立设计，不作对标参考。
- 以上工具类项目二次使用前核对 LICENSE。
- 需要补充的方向：流程图/BPMN 编辑器、接口文档生成、SQL 数据清洗脚本、数据看板组件等，可继续加入。
