# 物流 B 端 / 运输系统方向开源项目收藏

> 按个人职业方向筛选：B 端产品、TMS/OMS/WMS/3PL、国际空运与跨境履约、地址与单号数据处理、后端中台架构。
> 用途：产品参考、方案对标、技术选型、原型与需求拆解借鉴。
> 收藏方式：清单仓库 + 下方对应仓库已 Star。star 数与 fork 数为 2026-12-28 读取。

## 一、TMS 运输管理 / 整车快递履约

| 仓库 | 语言 | ⭐ Star | 说明与参考点 |
|---|---|---|---|
| [fleetbase/fleetbase](https://github.com/fleetbase/fleetbase) | JavaScript | 5195 | 模块化物流与供应链操作系统（LSOS），含车队管理、货运管理、库存、末端配送、实时轨迹与路线优化；REST API + 扩展体系，适合看海外物流平台整体架构与产品分层。 |
| [shuhongfan/sl-express](https://github.com/shuhongfan/sl-express) | CSS/Java 系 | 511 | 神领物流（对标顺丰类快递），四端协同：用户微信小程序、快递员 App、司机 App、后台 Web；覆盖寄件、取派件、运单、基础数据维护，适合看国内快递业务闭环与多端角色划分。 |
| [wucaibao/Y-oms-wms-tms-bms](https://github.com/wucaibao/Y-oms-wms-tms-bms) | 多端 | 70 | OMS+WMS+TMS+BMS 一体，含运输配送、装卸、面单、物流费用；H5/小程序/PDA/Web，面向品牌商、经销商、三方物流，多货主多仓多渠道场景可对标。 |

## 二、OMS 订单中台 / 履约

| 仓库 | 语言 | ⭐ Star | 说明与参考点 |
|---|---|---|---|
| [FJ-OMS/oms-erp](https://github.com/FJ-OMS/oms-erp) | Java | 1937 | 全渠道业务中台，OMS/电商 ERP + 库存 WMS + 财务；Spring Cloud/Istio 技术中台，适合看订单中台领域建模、前后端分离与部署方案。 |
| [dddplus/dddplus-demo](https://github.com/dddplus/dddplus-demo) | Java | 336 | 用 DDD 方法实现的复杂订单履约中台 OMS 示例，适合学习领域驱动设计、订单履约边界划分，可对照自己的 OMS/TMS 领域模型。 |
| [apache/ofbiz-framework](https://github.com/apache/ofbiz-framework) | Java | 1192 | Apache 开源 ERP，含订单、采购、库存、仓储、制造、CRM；大型 B 端业务模型与表结构可作为需求领域知识参考。 |

## 三、WMS 仓储 / 3PL

| 仓库 | 语言 | ⭐ Star | 说明与参考点 |
|---|---|---|---|
| [GreaterWMS/GreaterWMS](https://github.com/GreaterWMS/GreaterWMS) | Python | 4506 | 库存与仓储管理系统，源自福特亚太售后物流仓储供应链场景；可看仓储作业流程、库存模型与货位管理。 |
| [fjykTec/ModernWMS](https://github.com/fjykTec/ModernWMS) | Vue | 1838 | 轻量完整的开源 WMS，源自商业 ERP 项目剥离，面向中小物流企业，跨平台；适合看 WMS 界面与流程的精简实现。 |
| [openwms/org.openwms](https://github.com/openwms/org.openwms) | Java | 779 | 开源仓储管理系统，WMS 域 + WCS/TMS 域 + 连接器，强调可扩展对接 ERP 与现场设备，适合研究仓储与现场控制层的集成边界。 |

## 四、跨境 / 货代 / 国际履约

| 仓库 | 语言 | ⭐ Star | 说明与参考点 |
|---|---|---|---|
| [AgileShift/cargo_management](https://github.com/AgileShift/cargo_management) | Python | 135 | 面向货代公司的 ERPNext 货运管理方案；可看货代业务建模、费用与货件追踪。 |
| [MakeSomeFakeNews/lemon-ecom](https://github.com/MakeSomeFakeNews/lemon-ecom) | Java | 141 | 开源可私有化的跨境电商 ERP，覆盖多平台刊登、订单发货、FBA/海外仓、头程、采购、仓储财务；可对标跨境履约链路与订单拆分。 |

## 五、地址解析 / 单号与数据清洗（日常提效相关）

| 仓库 | 语言 | ⭐ Star | 说明与参考点 |
|---|---|---|---|
| [openvenues/libpostal](https://github.com/openvenues/libpostal) | C | 4941 | 全球地址解析与标准化 C 库，适合做收件人/目的地地址清洗、归一化、结构化匹配。 |
| [ldwonday/zh-address-parse](https://github.com/ldwonday/zh-address-parse) | JavaScript | 831 | 中国大陆收货地址智能解析，识别省市区、详址、姓名电话，适合国内运单/地址数据治理参考。 |

## 六、关注维度（看开源项目时建议对照的清单）

- 业务链路：下单 → 审单 → 分单 → 调度 → 派车 → 轨迹 → 回单 → 结算 → 对账
- 角色拆分：货主、客服、调度、承运商、司机、仓储、财务
- 单据与状态机：订单、运单、包裹、费用单、异常单的状态流转
- 数据模型：货主、仓库、线路、运价、计费规则、目的港/国家/地点主数据
- 接口与对接：API、报文、EDI、面单、标签、第三方轨迹
- B 端产品：权限、数据范围、审批流、操作手册与异常处理

## 备注

- 以上项目 license 与可商用范围各不相同，二次开发或商用前请逐个核对 LICENSE。
- Star 仅作收藏标记，不等同于生产可用；优先看 README、Issue 更新时间与活跃度。
- 如需补充：空派/专线、报关单证、运价系统、路由规划、轨迹聚合、BI 报表等方向可继续加。
