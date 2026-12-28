# 个人 GitHub 收藏（产品提效、建模工具、摸鱼辅助）

> 定位：资深物流 B 端产品经理，具备网络货运、三方/四方物流、出口运输系统经验，业务方案可独立设计。
> 不收对标业务系统（TMS/OMS/WMS 成品）；这里只放能直接提升日常效率、辅助建模的工具类项目，以及方便专注/摸鱼的小工具。
> 清单仓库 + 对应仓库已 Star。star 数为 2026-12-28 读取。

## 一、原型 / Mock 数据（配接口原型、演示用）

| 仓库 | 语言 | ⭐ Star | 用途 |
|---|---|---|---|
| [nuysoft/Mock](https://github.com/nuysoft/Mock) | JavaScript | 19537 | 模拟数据生成器，按规则批量造运单、订单、地址、费用等演示数据，原型联调和 Demo 可直接用。 |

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

## 五、Windows 效率神器（日常操作提效）

| 仓库 | 语言 | ⭐ Star | 用途 |
|---|---|---|---|
| [microsoft/PowerToys](https://github.com/microsoft/PowerToys) | C | 143137 | 微软官方 Windows 效率套件：窗口布局、批量重命名、颜色拾取、快捷查找、鼠标工具等，B 端多窗口办公很实用。 |
| [Lertaro/Lertaro](https://github.com/Lertaro/Lertaro) | C# | 1662 | 本地文件秒搜启动器，Everything/Listary 平替，NTFS 即时索引，找 Excel、文档、代码很快。 |
| [jimuzhe/tiez-clipboard](https://github.com/jimuzhe/tiez-clipboard) | Rust | 3237 | 跨平台剪贴板历史管理器，文本/图片/链接/文件可搜索、打标签，少重复复制粘贴。 |
| [learnbyexample/Command-line-text-processing](https://github.com/learnbyexample/Command-line-text-processing) | Shell | 10181 | 命令行文本处理速查：查找、替换、去重、排序、格式化，批量处理日志/表格文本时翻命令。 |

## 六、专注 / 摸鱼辅助（节奏与摸鱼小工具）

| 仓库 | 语言 | ⭐ Star | 用途 |
|---|---|---|---|
| [ayoisaiah/focus](https://github.com/ayoisaiah/focus) | Go | 583 | 命令行番茄钟，支持 Windows/macOS/Linux，工作节奏和休息提醒；可当成专注计时工具。 |

> 说明：GitHub 上纯「一键摸鱼、老板键、伪装工作表」类项目质量参差、风险较高，未纳入。专注计时 + 高效干完活，才是最稳妥的摸鱼方式；需要本地壁纸、白噪音、桌面便签类可再补。

## 说明

- 成品 TMS/OMS/WMS/货代 ERP 未纳入收藏，业务方案独立设计，不作对标参考。
- 以上工具类项目二次使用前核对 LICENSE。
- 还可补充：流程图/BPMN 编辑器、接口文档生成、SQL 数据清洗脚本、数据看板组件、本地笔记等。
