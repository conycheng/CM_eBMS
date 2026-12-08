# 01.00.CM.eBMS — eBMS 业务管理系统

> 当前路径：`E:\Code\01.00.CM.eBMS`（历史路径 `01.04.CM.eBMS`，旧路径仅用于历史引用）
> 整理状态：2026-11-15 纳入统一整理（隔离产物）；2026-11-19 建立 GitHub 规范与 Git 跟踪，完成去重、版权统一 1992-2004 与复核补漏；2026-12-07 补齐缺失规范文件并生成 Git 仓库归档包；2026-12-08 以当前目录文件为准统一版权、清理旧历史并重建仓库
> 当前规模：以当前磁盘文件重建单一提交仓库，规模见 `tracking/baseline.tsv`；`reports/`、`snap/`、
> `dist/` 不入库，故工作区文件总数大于入库文件数

## 1. 定位

润迅 **eBMS 业务管理系统**（采购、库存、销售、财务报表及 GSM 手机业务扩展）的 J2EE 源码。依据：`CMS立项申请书.doc`、`CMS产品化工作计划.doc`、`eBMS-GSM 需求分析报告.doc`，以及 `web.xml` 中 `display-name=ebms` 与存储过程名（采购订单/库存/手机收入/首发）。

## 2. 技术栈

- **J2EE / Servlet + EJB 2.x**：`javax.servlet.*`、`ejbserver/` 包、`weblogic.jndi.WLInitialContextFactory`、`t3://` 协议、连接池 `ebmsPool`。
- **应用服务器**：WebLogic（连接端口 8080 与 8001 两个版本）。
- **数据库**：Oracle（`DB_SID`、`DB_PORT=1521`，SQL 使用 `to_date` / `trunc`）。
- **构建**：Ant（`CMS/source/build.xml`）。
- **接口**：348 个 `.dtd` 为 XML 业务报文定义（含 `user_name` / `password` 字段定义，非凭据）。
- **编码**：页面 `charset=gb2312`，字体宋体。目录时间戳 2007 年。

## 3. 目录结构

```
01.00.CM.eBMS/
├── CMS/                       # 产品化版本（1006）
│   ├── document/              # 含 工作总结/
│   ├── smallClient/           # 小客户端
│   └── source/
│       ├── build.xml
│       ├── etc/               # web.xml、CMC.ini
│       ├── image/
│       ├── lib/               # 依赖 jar 已隔离，目录空
│       ├── src/               # 191 个 Java
│       └── web/               # 752 个 JSP
├── ebms_code/                 # 更完整的快照（1677）
│   └── sourcecode/
│       ├── dtd/               # 348 个报文定义
│       ├── javasource/        # 481 个 Java：servlet/ ejbserver/ client/ report/
│       ├── jsp/               # 749 个页面
│       ├── sp/                # 37 个存储过程
│       ├── szprint/
│       ├── etc/ image/
│       └── 顶层 jxc.sql、install_ebms.sh、调查表 doc、vno.ppt
└── Ebms-GSM/                  # 需求/设计/计划（3）
```

## 4. 源码入口

- Web 描述符：`CMS/source/etc/web.xml`（L4 `display-name=ebms`、L17 初始化 Servlet `cm.CM_InitServlet`、L21 `CNFG_FILE`）。
- 初始化：`CMS/source/src/servlet/CM_InitServlet.java`、`CM_SystemInit.java`。
- 首页：`CMS/source/web/index.jsp`、`ebms_code/sourcecode/jsp/index.jsp`。
- 业务包：`ebms_code/sourcecode/javasource/` 下 `servlet/189`、`ejbserver/225`、`client/38`、`report/29`。
- 共享包含：`CMS/source/web/incl/common.inc`、`ebms_code/sourcecode/jsp/commom.inc`（后者文件名拼写为 `commom`）。

## 5. 数据库

- 查询脚本：`ebms_code/jxc.sql`（涉及 `store_sum`、`retail_tran`、`distribute` 等表）。
- 存储过程：`ebms_code/sourcecode/sp/`（37 个），如 `sp_caigoudindan.sql`（采购订单）、`sp_kuncunzhanglin.sql`（库存账龄）、`sp_mobileshouru.sql`（手机收入）、`sp_financial_daily_report.sql`。
- 连接配置键名：`CMS/source/etc/CMC.ini` L3–L7（`DB_HOST` / `DB_PORT` / `DB_SID` / `DB_USER` / `DB_PSWD`）、L8 `CTX`。

## 6. 本次整理（2026-11-15）

| 类别 | 文件数 | 逻辑大小 |
|---|---:|---:|
| `archive` | 1 | 9.4 MB |
| `dependency` | 1 | 0.9 MB |
| `native` | 28 | ~0 MB |
| `log` | 47 | 0.7 MB |
| **合计** | **77** | **~11 MB** |

全部移入树外隔离区，逐条可还原；零丢失核验 `ALL_OK=1`。源码与文档字节未改。

## 7. 待人工处置

- **双版本源码**：`CMS/` 与 `ebms_code/` 高度重叠（web 层 705/752 个相对路径相同，Java 层 188/191 相同）。`ebms_code` 更完整（Java 481 vs 191），疑为同一系统的不同时间快照；需判定主次后再去重。
- **配置不一致**：两份 `web.xml` 的 `display-name` 分别为 `ebms` 与 `MyWebApp`；两份 `CMC.ini` 的 `T3SERVER` 端口为 8080 与 8001。
- **凭据复核**（仅路径+行号+键名，不记录明文值）：
  - `CMS/source/etc/CMC.ini:6` [DB_USER]、`:7` [DB_PSWD] — 数据库连接口令，风险最高。
  - `ebms_code/sourcecode/javasource/ejbserver/PowerCheck.java:71` [password]、`:95,:96,:97` [passwd]。
  - `ebms_code/sourcecode/javasource/ejbserver/gsm/ejbGSMServiceEJB.java:317` [Password]。
  - 348 个 DTD 中的 `password` 为 XML 报文字段定义，非凭据；登录表单字段名未计入。
- **空目录（6 处，Git 不跟踪空目录，仅文件系统残留）**：`CMS/document/工作总结/`、
  `CMS/smallClient/`、`CMS/source/lib/`（jar 已隔离）、
  `ebms_code/sourcecode/javasource/report-gz/`、`ebms_code/sourcecode/javasource/report-sz/`、
  `ebms_code/sourcecode/jsp/cmc/ck/ck009/`。

## 8. 约定

- 源码保留 GBK 原始字节；本文档为 UTF-8。
- 依赖 jar 已隔离，工程无法直接构建；归档以检索与取证为首要目标。

## 9. GitHub 规范与跟踪（2026-11-19）

本仓库已按统一归档规范初始化 Git 跟踪，元文件与跟踪设施如下：

| 类别 | 文件 | 用途 |
|---|---|---|
| 规范 | `LICENSE`、`CONTRIBUTING.md`、`CODE_OF_CONDUCT.md`、`SECURITY.md`、`CHANGELOG.md` | 归档权利、贡献规则、行为准则、凭据风险与变更记录 |
| 格式 | `.gitattributes`、`.editorconfig`、`.gitignore` | 保留 GBK 原始字节；忽略编译产物、日志与本地凭据回填文件 |
| Issue | `.github/ISSUE_TEMPLATE/bug_report.md` | 归档问题与凭据风险反馈（只填路径行号，不贴明文） |
| 跟踪 | `scripts/track_archive.sh`、`tracking/baseline.tsv`、`reports/` | 资产清单、基线漂移、结构校验与凭据计数 |
| CI | `.github/workflows/archive-tracking.yml` | push / PR / 每周一自动运行，报告作为 Artifact 上传 |

常用命令：

```bash
# 生成本地跟踪报告（只读归档资产，不改动源码）
bash scripts/track_archive.sh

# 查看报告
cat reports/tracking-report.md
```

**凭据状态（2026-12-08 更新）**：历史明文口令已按 `SECURITY.md` 完成原地脱敏，
并以单提交重建仓库，Git 历史中不含明文；部署占位符 `__SET_AT_DEPLOY__` 不得入库。
CI 只统计疑似含凭据文件数量，不输出明文。详见 `SECURITY.md`。

## 10. 去重与版权声明（2026-11-19）

本轮在既有归档基线上完成两项整理，均已提交 Git、可追溯、可还原。

**重复文件去重**：全树以 md5 分组，仅对「`CMS/` 与 `ebms_code/` 两快照中相对路径一一对应
且内容完全相同」的副本动手——保留 `CMS/`（产品化版本），将 331 个 `ebms_code/` 副本
与 1 个空文件移入树外隔离区 `/media/HuaWei-Pk/Mobile Code/Code/.ebms_trash/`（原相对路径保存）。
索引内资产由 2695 降为 2362 项（`tracking/baseline.tsv` 共 2363 行，含 1 行表头）。同快照内不同路径的模板化业务文件不视为冗余，全部保留。

还原（需要时，把某文件从隔离区移回）：

```bash
# 例：还原单个文件
mv "/media/HuaWei-Pk/Mobile Code/Code/.ebms_trash/ebms_code/sourcecode/image/logo.gif" \
   "/media/HuaWei-Pk/Mobile Code/Code/01.04.CM.eBMS/ebms_code/sourcecode/image/logo.gif"
# 全部还原（整目录反向 mv）
mv "/media/HuaWei-Pk/Mobile Code/Code/.ebms_trash/ebms_code" \
   "/media/HuaWei-Pk/Mobile Code/Code/01.04.CM.eBMS/_restored_ebms_code"
```

**统一版权声明**：全部 2287 个代码文件现含同一条声明：

```
Copyright (c) 1992-2004 China Motion IT Ltd. All rights reserved.
```

覆盖范围：1882 个 Java / JSP + 405 个其他代码文件（DTD / SQL / JS / CSS / INC / XML / INI / SH / HTML）。
原先 1722 处 `Copyright (c) ChinaMotion...`、237 处 `2001 China-Motion`、31 处 `2000 SHENZHEN CHINA MOTION`
及 1 处 `&copy; 2002 Shenzhen Chinamotion` 均已替换为上述单行声明，原中文「版权所有」行已移除。
写入为字节级操作，GBK 编码、CRLF/LF 与业务字节保持不变，脚本幂等（复跑新增 0）。
凭据文件路径与风险等级未变（见 `SECURITY.md`）；公开推送前仍须脱敏。

## 11. 复核补漏与版权统一（2026-11-19 第四轮）

复核发现上一轮遗漏两类问题，均已处置：

1. **跨快照重复图片**：`ebms_code/sourcecode/jsp/photo.gif` 与 `CMS/source/image/photo.gif`
   md5 一致（3541 字节）。保留 `CMS/` 中的正确路径，错位副本移入树外隔离区
   `/media/HuaWei-Pk/Mobile Code/Code/.ebms_trash/EBMS_purify_20261119_2/`。
   对账 2369（树内）+ 1（隔离）= 2370，`MOVE_ALL_OK=1`。
2. **版权文案不统一**：上一轮 1722 个文件写的是 `Copyright (c) ChinaMotion...`，
   160 个文件保留 2001 年 `China-Motion Co.Ltd` 声明，其余代码文件没有版权头。
   本轮全部统一为 `Copyright (c) 1992-2004 China Motion IT Ltd. All rights reserved.`。

校验：2287 个文件被修改；归一化后业务字节差异 0；GBK/UTF-8 解码失败 0；
旧版权声明残留 0；幂等复跑改动 0。完整改动前备份（含 `.git`）位于
`/media/HuaWei-Pk/Mobile Code/Code/.ebms_trash/EBMS_PRE_1992_BACKUP_20261119/`。

本轮**未改写 Git 历史**：历史提交保留原始归档记录，声明统一作用于当前工作树与后续提交。
还原命令见 `CHANGELOG.md` 与隔离区 `ISOLATION_REPORT.md`。

## 12. 复核与代码结构梳理（2026-11-21）

用户再次提交同一整理请求后，重新做独立只读盘点，确认前序清理结论成立：**垃圾/编译产物/依赖包 0、
空文件 0、跨快照重复 0、代码版权覆盖 100%（2292 个文件命中目标声明）、基线漂移 0/0/0**。
同快照内 72 组 / 262 个模板化页面重复均有独立业务引用，继续保留。未再删除任何源码或资产文件。

本轮订正文档计数口径（跟踪 2366 / 归档资产 2362 / 基线 2363 行含表头），
补齐空目录清单至 6 处，并新增 AST 级代码结构梳理：563 个 Java 文件解析出 561 个类型
（类 533 / 接口 28）、27 个包、1887 个非构造器方法、1450 个构造器、4283 个字段。
两处解析失败均为上游遗留语法（`RequestController.java:12` 缺分号；
`SalesPlan.java` 使用 Java 5 之前的 `enum` 标识符），属取证内容，按「源码字节未改」原则保留。

完整证据与残留风险见 `reports/复核报告-2026-11-21.md`（该目录不入库）。

## 13. 规范补齐与 Git 仓库归档（2026-12-07）

- 目录已由 `01.04.CM.eBMS` 变更为 `01.00.CM.eBMS`，原有 `.git` 未随目录保留；
  本轮重新初始化 Git 仓库（分支 `main`）。
- 磁盘上的 `Cms/`、`ebms-Gsm/` 与历史基线/文档中的 `CMS/`、`Ebms-GSM/` 仅大小写不同，
  已恢复历史大小写并同步 Git 索引（逐文件哈希核验一致，业务字节未改）；
  这样可避免 Windows 与 Linux 间约 1012 项的虚假路径漂移。
- 基线曾记录 `.gitignore`、`.gitattributes`，但磁盘缺失，已重建；另补齐
  `NOTICE.md`、`.github/ISSUE_TEMPLATE/bug_report.md`、`.github/workflows/archive-tracking.yml`。
  `scripts/track_archive.sh` 将 `dist/*` 纳入清单排除口径，规避 bundle 自引用漂移。
- 全树只读扫描 2362 个受检文件：空文件 0、垃圾/备份/日志 0、编译产物与依赖包 0、
  **跨快照重复 0**（历轮已把 `CMS/` 与 `ebms_code/` 的 331 个对应副本隔离）。
- 仍有 71 组 / 189 个同快照内重复文件（约 180 KiB），均为**有独立业务路径的模板副本**：
  逐交易 DTD 报文定义（如 `in_ck010202_01.dtd` 对应 `ck010202` 交易）、
  各模块本地引用的 `indexout.jsp` / `navigator.jsp`、以及不同包中的同名 Java 类。
  抽样引用核查确认这些路径被 JSP/Java 使用（例如 `in_cg02015010save.dtd` 被
  `02015010_bridge.jsp` 引用，`Xs_001_0502` 在 `web.xml` 与多个 JSP 中被引用）。
  删除会破坏归档路径语义与交易可追溯性，故**继续保留**，仅登记不删除。
- 统一版权声明 `Copyright (c) 1992-2004 China Motion IT Ltd. All rights reserved.` 保持不变；
  源码与文档字节未改。扫描明细见 `E:\Code\.ebms_trash\scan.json`。

## Git 仓库与归档包（2026-12-08 重新生成）

旧 bundle（2026-12-07，含明文口令的历史）已隔离至 `E:\Code\.ebms_backup_20261208\`，
以下为脱敏后重新生成的上传文件包：

| 文件 | 用途 | SHA-256 |
|---|---|---|
| `dist/CM_eBMS.bundle` | 完整 Git 仓库（单提交，含 refs/heads/main 与 HEAD） | `9e11d6d0f5e27d317ed0ad3e71f42db5fef951ac335c9d439a1b524f93862e6c` |
| `dist/CM_eBMS_source.zip` | 源码上传包（2,846 个入库文件，不含 .git / snap / dist / reports） | `f360b5d859b9df8e9df10883280417cc2fbbea823b3e2123822a3e8ac8d70c87` |

校验清单见 `dist/CHECKSUMS.md`，单文件校验见同目录 `.sha256`。

- 恢复仓库：`git clone dist/CM_eBMS.bundle <目录>`；`git bundle verify` 通过并已实测克隆还原
  （1 提交 / 2,846 文件 / 版权 2655/2655 / 凭据核验 `verified=5 problems=0` / 明文 0）。
- zip 完整性校验通过，解压后 2,846 个文件，明文与版权状态一致。
- 这些产物属仓库自身导出，不计入资产基线；bundle 无法包含生成它自身的后续提交，属预期。

## 14. 版权统一与仓库重建（2026-12-08）

本轮以**当前磁盘文件为准**，不沿用旧 `.git` 中的历史处理结果。

- **版权统一**：新增 `scripts/unify_copyright.py`（幂等、字节安全、`--dry-run` 支持）。
  对 2655 个代码文件统一为 `Copyright (c) 1992-2004 China Motion IT Ltd. All rights reserved.`：
  481 个已符合，2174 个为新增或替换（JSP 1234、Java 615、DTD 258、SQL 50、其他 17）。
  写入保持 GBK 原始字节与 CRLF/LF 换行原貌；第三方 BEA / WebLogic / Sun 声明未删除。
  复跑改动 0，旧 China-Motion 声明残留 0。
- **路径规范**：`Cms/` → `CMS/`、`ebms-gsm/` → `Ebms-GSM/`，与历史基线及跟踪脚本一致。
- **排除运行时快照**：`.gitignore` 新增 `snap/`（WebLogic 快照，约 8000 项非项目资产）与
  `dist/`（旧仓库 bundle），避免与源码归档混淆。
- **清理旧历史**：删除旧 `.git`（6 个提交），以 `main` 分支单提交重建；旧元数据外置备份于
  `E:\Code\.ebms_backup_20261208\`。当前磁盘缺失的 12 个历史二进制文档未从旧历史恢复。
- 常用命令补充：

```bash
# 预览版权统一改动（不写盘）
python scripts/unify_copyright.py --dry-run

# 重新执行版权统一（幂等）
python scripts/unify_copyright.py
```
