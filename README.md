# 知华 FinAgent｜企业财务智能体工作平台


## 外币凭证折算与尾差门槛 · 两期差异复核

**共用电脑交接：** 点击「结束本次核算」清除本页凭据、输入、基线和结果。接口返回 401 或 403 时也会清除。此操作不退出原业务系统；交接前请另行退出原系统并妥善处理已下载文件。

登录 [专项业务核算](/operations.html)，核算后点击「设为基线」，调整本期明细或日期，重新核算并点击「对照两期」。同一编号忽略大小写，按结论定位恶化、改善及持续异常，展开指标即可核对本位币借方元、本位币贷方元、折算差额元。支持按变化类型筛选、导出带原值和新值的 CSV。缺失不等于整改完成，改善也可能仍待复核。

登录后 POST `/api/operations-review/movement`，提交 `{"baseline":原核算输入,"current":本期核算输入}`（两份均使用 evaluate 的请求格式，整体 256 KiB 及原解析预算）。服务端独立重算，不接受外部指定结论；无审批或业务写入。页面基线只在本次会话中暂存，重新加载后清除。

## 本次升级：外币凭证折算与尾差门槛

将外币借贷按统一汇率分别折算到本位币分，计算舍入尾差与允许调整限额。只核算，不自动生成或过账调整凭证。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

这是**只读核算**：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。
## 本次功能更新：凭证分录借贷核验

按币种和两位小数校验分录，计算借贷合计与差额，拒绝双向金额、重复行号和精度丢失；不自动入账。 登录后从「业务计算工具」进入，支持真实后端校验与结果导出。详见[接口、示例与边界说明](docs/AI_BUSINESS_UPGRADE_20261023.md)。本次不改变既有许可及联系方式。

[简体中文](README.md) | [English](README.en.md)

**社区源码版 / Java + Vue + MySQL / 管理端 + 财务人员 H5 工作台**

[知华科技官网](https://www.zhuatech.cn/)　·　[系统架构](docs/architecture.md)　·　[数据模型](docs/database.md)　·　[API](docs/api.md)

![FinAgent 财务智能体月结驾驶舱](docs/images/finagent-close-dashboard.png)

## 为什么做 FinAgent

月结、对账和政策核验包含大量重复检查，却又不能越过会计判断与内部控制。ZhuaTech FinAgent 将数据勾稽、差异解释、凭证建议和复核证据组织成任务流：智能体负责准备，会计负责判断，审批人负责授权。

| 工作域 | 社区版能力 | 控制边界 |
| --- | --- | --- |
| 对账 | 总账/子账勾稽、未达项分类 | 不自动核销 |
| 月结 | 日历、依赖、完整性检查、差异解释 | 不自动关账 |
| 凭证 | 生成凭证建议及政策依据 | 仅草稿，不自动记账 |
| 费用 | 政策匹配、例外抽查 | 大额与例外人工复核 |
| 资金 | 回单核对、权限检查 | 不发起支付 |

![FinAgent 总账会计移动任务页](docs/images/finagent-task-h5.png)

交易内控评估支持异常评分、大额交易、跨境属性、附件完整性和人工越权请求的组合判断。系统返回 `PASS`、`REVIEW` 或 `BLOCK`，并列出必须执行的控制措施；任何付款和记账动作仍需经过企业现有审批链。

## 本地体验

前端采用 Vue 3、Pinia、Vue Router、Axios、Vite；后端采用 Java 21、Spring Boot、Spring Security、JWT、JPA、Flyway；数据库为 MySQL 8，Java 工程包为 `cn.zhuatech.finagent`。

```bash
cd frontend && npm install && npm run dev:demo
```

访问 `http://localhost:5173`。管理端账号：`planner / Demo@2026`；会计端账号：`operator / Demo@2026`。默认 `AgentRuntime` 是本地演示实现，不包含真实财务数据、模型密钥或外部系统调用。

## 授权声明

本工程仅允许个人学习、研究及非商业技术交流，**不得用于商业用途**。包括企业内部生产使用、SaaS、项目实施交付、付费培训、商业分发或品牌替换在内的商业行为，必须先取得上海如静知华信息科技有限公司书面授权，详见 [LICENSE](LICENSE)。

如需财务智能体深度开发、模型接入、私有化部署与商业授权，请访问[知华科技（上海如静知华信息科技有限公司）官网](https://www.zhuatech.cn/)或扫码沟通：

| 微信一 | 微信二 |
| --- | --- |
| ![微信咨询二维码一](docs/images/zhuatech-wechat-consulting.png) | ![微信咨询二维码二](docs/images/zhuatech-wechat-consulting-2.png) |

SEO 关键词：财务智能体、Finance Agent、智能月结、自动对账、差异分析、财务共享中心源码、Java Vue 财务系统、知华科技。

## 财务关账准备度

新增 `POST /api/finagent/insights/close-readiness`，汇总主体关账、对账、重大调整和待审批任务，输出 `READY`、`REMEDIATE` 或 `BLOCK_CLOSE`。

## 企业级智能凭证建议发布

新增 `POST /api/enterprise/finagent/journal-proposal-release`，覆盖凭证、期间、借贷、科目主体、职责、税务、重复、审计和冲销，返回 `POST / REVIEW / BLOCKED`。详见 [凭证发布说明](docs/ENTERPRISE_JOURNAL_RELEASE.md)。

## 输入对照与版本化快照

在既有「外币凭证折算与尾差门槛」基础上，新增 `/comparison.html`：基准与候选两组数据都由当前真实算法重算，按编号展示新增、移除、逐字段变化和精确数值差，支持筛选、分页和全量导出。原核算入口可导出输入快照，对照页经后端完整校验后整体导入；失败不覆盖当前输入。

快照区分项目、字段契约及算法版本。建议较宽松不代表风险已下降，输入摘要不是签名；操作人和时间仅为响应元数据，不是持久化审计。本次未新增模型调用或业务写入，也不代表全系统生产认证。详见[输入对照操作与接口说明](docs/INPUT-COMPARISON.md)。
