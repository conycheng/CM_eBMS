# 安全政策

## 支持范围

本仓库是历史归档，**不提供安全修复或版本支持**。源码依赖 WebLogic 8.x / EJB 2.x、
Oracle 与 GB2312 页面编码，不建议直接部署到生产环境。

## 凭据风险（已于 2026-12-08 完成脱敏）

> **本仓库的历史明文凭据已按本文件规则完成原地脱敏，并以单提交重建仓库，Git 历史中不再包含明文。**
> 核验脚本：`scripts/sanitize_credentials.py`（脚本故意不保存历史明文值，只核验占位符与脱敏状态；
> 不动变量名、方法名、DTD 报文字段与登录表单字段名）。

已完成的处置（仅路径与位置，不记录原明文值）：

| 文件 | 处置 |
|---|---|
| `CMS/source/etc/CMC.ini` | `DB_USER`、`DB_PSWD` 值 → `__SET_AT_DEPLOY__` |
| `CMS/source/src/ejbserver/CMCStartup.java` | `setUser` / `setPassword` 字面量 → `__SET_AT_DEPLOY__` |
| `CMS/source/src/ejbserver/DBParams.java` | `DB_USER`、`DB_PSWD` 字面量 → `__SET_AT_DEPLOY__` |
| `ebms_code/ebms_update/ebms/ebms_sale/DBParam.java` | `USER_ID`、`PASSWORD` 字面量 → `__SET_AT_DEPLOY__` |
| `CMS/smallClient/smallclient.exe` | ODBC 连接串 `UID` / `PWD` → 等长 `_` 掩码（二进制不可增长，属例外） |

复核结论：

- `ebms_code/sourcecode/javasource/ejbserver/PowerCheck.java`、`ejbGSMServiceEJB.java`
  中的 `password` / `passwd` / `Password` 均为**运行时变量赋值或数据库读取**，无硬编码明文，
  无需脱敏。
- `ebms_code/sourcecode/jsp/CMC.ini` 无口令字段。
- 348 个 `.dtd` 中的 `password` 为 XML 报文字段定义，登录表单字段名为界面控件，均非凭据。
- 公开推送前复核命令：`python scripts/sanitize_credentials.py`（应输出 `verified=5 problems=0`）。

部署回填规则不变：占位符 `__SET_AT_DEPLOY__` 仅允许在部署环境回填真实值，回填不得进入仓库。

## 报告安全问题

通过 GitHub Issue 报告，但**不要贴出明文凭据或真实内网地址**。涉及敏感内容时只给出文件
路径与行号，维护者会按上表约定处理。

## 已知风险（归档注记）

- 早期 J2EE 鉴权逻辑（`PowerCheck`、`ejbGSMServiceEJB`）依赖明文口令比较。
- 页面 `charset=gb2312`，输入校验缺失，存在注入与编码绕过风险。
- WebLogic `t3://` JNDI 连接与连接池 `ebmsPool` 缺少现代传输加密。

这些风险在归档阶段只登记、不修改源码；任何修复都需要完整回归验证。
