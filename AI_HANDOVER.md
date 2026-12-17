# AI 交接手册 — DctMCULang 扩展 + dctmcu-asm skill

## 本次改动（2026-12-16）

**新增用户级 skill `dctmcu-asm`**，位于 `C:\Users\Administrator\.workbuddy\skills\dctmcu-asm\`
（=`E:\workbuddy-data\skills\dctmcu-asm\`，两路径是同一 junction）。

目的：让 AI 写 PDK/HXW/NY/XC 汇编时先读规则、按规则生成、跑 CLI 校验到 0 错误再交付。

### 做了什么
- `scripts/checkers/{syntaxChecker,NYsyntaxChecker,HXWsyntaxChecker,XCsyntaxChecker}.js`
  = 本扩展 `npm run compile` 产物 `out/*.js` 的拷贝。**与扩展规则同源，勿手改**。
- `scripts/vscode-shim.js` — 最小 `vscode` shim（只实现 `Range` / `DiagnosticSeverity` / `Uri.joinPath` / `Position`），让编译后 checker 在纯 Node 跑。
- `scripts/check.js` — CLI：`node check.js <file.asm> [--lang PDK|NY|HXW|XC] [--json]`；
  退出码 0=0 错误 / 1=有错 / 2=用法或头识别失败。
- `references/header.md` + `pdk-pfs122.md` / `ny.md` / `hxw.md` / `xc.md` — 从四个 checker 源码提取的指令集/操作数规则/文件头真值。
- `SKILL.md` — 6 步工作流（定型号→读规则→生成→校验→修到0错→交付）。
- `assets/templates/` — 标准结构/驱动模板空架子，按用户后续素材逐步补。
- 根目录 `dctmcu-asm.zip` = 打包产物（已通过 skill-creator 校验）。

### 为什么这么做
- 不重写规则：直接复用扩展编译产物，避免 skill 与扩展规则漂移。
- 文件头真值以 `extension.ts` 为准：`;//@@@XXX inst###`（`@` 在前 `#` 在后，NY 是 3 个 `#`）。README 的 4 个 `#` 是错的。
- CLI 层兜住上游 checker 的 `expandDefines(undefined)` 崩溃（PDK 逗号操作数错位时触发），转成诊断而非进程退出。

### 影响面
- 不改扩展源码行为。本次 `npm run compile` 只刷新了 `out/`（构建产物）。
- `git status` 里 `src/HXWsyntaxChecker.ts`、`src/NYsyntaxChecker.ts`、`syntaxes/DctHXW.tmLanguage.json` 的修改是**本次任务之前就存在的用户改动**，未触碰、未提交。
- `dctmcu-asm.zip` 是未跟踪新文件，按用户 Git 纪律**未提交**。

### 未验证项 / 已知边界
- 端到端测过：NY 错例（非法 `mov`/`goto` 被抓）→ 改用合法指令后 0 错误；错误头 `inst####` 正确报 exit 2。
- PDK `pdktest.asm` 会触发上游 checker 内部异常，CLI 已兜住并提示，但该行本身仍需人工改成标准操作数格式。
- XC checker 只查指令合法性 + 操作数个数，不查数值范围/标签，生成时需自行复核。
- NYIDE 汇编的顶层代码/`#` 前缀/禁止符号等铁律属于用户长期规则，skill 的 `SKILL.md` 已列速查，但**未做自动化脚本检查**（用户另有 `wBrushDrive/tools/check_nyasm.py`）。

## 补充（2026-12-16 下午）：资料库通读与索引

用户给了 6 个资料目录（共约 4.7G / 6 万文件）：`dctek_sdk`、`E:\IC\{HXW,PDK,NY,XJW,RF2G4}`。
策略：SDK 精读、datasheet 按指令/寄存器章节提取（PDF 转 md 到 `%TEMP%\dctpdf\`）、例程挑代表。

新增两份 skill 参考文档（已纳入打包、校验通过）：
- `references/sdk-catalog.md` — dctek_sdk 驱动库索引（DELAY/UART/PWM/Touch/PID/OS/2G4 等 20+ 模块）、宏/变量命名约定、中断保护标准结构。
- `references/rf-chips.md` — RF 芯片速查（PAN211x/LT8960L/YH350/HS6220/WL1601/X2426B），含 PAN211x 发射流程与排障、LT8960L BLE 广播要点。
- `references/ny.md` 增补：用官方 NYASM_UM_v5.1 PDF 确证条件编译/宏/伪指令铁律。
- `references/header.md` / SKILL.md 不动核心逻辑。

**未改任何 SDK 源码、未改任何 IC 库文件**（用户明确要求"改的地方都要问我"）。

### 4 个疑点已由用户拍板（2026-12-16 16:04）
1. DS1302 `;//@@@@` → **不理会**（可能是没写完的程序），勿改。
2. x2426B 滚码区 → **先不动**；将来做上位机 py 工具自由配置后再完善；不清楚的地方不乱动。
3. WasmOS 绝对路径 → **不改 SDK 源码**；约定：遇到时复制文件进当前工程、把路径按当前工程改即可（已写入 SKILL.md「处理 SDK 文件时的路径约定」）。
4. HXW 双风格 → **主用用户 MOVAR 风格，同时兼容 B0MOV/JMP/PFLAG 风格**（已写入 hxw.md）。
   - ⚠ 技术限制：当前 HXW checker 白名单只有 MOVAR 风格，B0MOV 会被误判非法；官方编译器手册无完整 B0MOV 指令表。真兼容需扩充 checker 白名单（待用户确认，未擅改）。
5. `XC8PT8503_XC8PT8504-V1.1.pdf` 单份提取失败（exit 127，疑文件本身问题），同目录 XC8M8532 可提取；XC 指令集已从 checker 源码入库。

## 补充（2026-12-16 16:35）：SKILL.md 精简 + 启用确认

- **SKILL.md 从 6063 B / 93 行精简到 3610 B / 50 行（-40%）**：细节全部下沉到 `references/`，正文只留核心 6 步工作流 + 硬约束 + 资源索引。触发时加载的 token 大幅下降。
- **新增「启用确认」关卡**（用户选方案 B）：skill 被触发后，第一步先问用户本次是否启用完整流程；用户说不用 → 不读 references、不跑校验器，直接普通回答。用户点名"用 dctmcu-asm skill"视为已启用。
  - 平台查证结论：frontmatter 只有 `disable` / `user-invocable` / `allowed-tools` 等字段，**没有"触发时弹窗确认"的开关**。加载发生在确认之前，所以确认只能写在正文里、由模型执行。方案 A（默认禁用手动开）用户未选。
- 校验输出默认用人类可读格式（`node check.js <file>`）省 token，`--json` 只在需机器解析时用。
- 重新校验打包通过；CLI 回归测试 `test_pdk_ram.asm` 仍 0 错误。

## 补充（2026-12-16 16:40）：跨工具安装

用户要在多款 AI 编程工具里用同一 skill。查证结论：Agent Skills 已是开放标准（agentskills.io），SKILL.md 格式跨工具通用，复制目录即可，无需改格式。

已安装到 5 处（每处复制完整 15 文件，MD5 与源一致）：
- `~/.qoder/skills/dctmcu-asm/`（Qoder 国际）
- `~/.qoder-cn/skills/dctmcu-asm/`（Qoder CN）
- `~/.trae-cn/skills/dctmcu-asm/`（Trae CN；官方国际版是 `~/.trae/skills/`，本机装的是 CN 版故为 `.trae-cn`）
- `~/.zcode/skills/dctmcu-asm/`（ZCode）
- `~/.workbuddy-ai/skills/dctmcu-asm/`（WorkBuddy AI / 国际版）

验证：在 Qoder CN 副本上跑 `scripts/check.js`，0 错误；五份 SKILL.md MD5 与源相同。
重启对应 IDE 后生效；对话框输入 `/` 或点名"用 dctmcu-asm skill"可查看/触发。

⚠ **维护提醒**：现在有 6 份副本（含 WorkBuddy 源 `E:\workbuddy-data\skills\dctmcu-asm`）。以后改 skill 规则，必须同步全部 6 处，否则各工具规则不一致。同步命令：
```bash
SRC="E:/workbuddy-data/skills/dctmcu-asm"
for D in ~/.qoder/skills ~/.qoder-cn/skills ~/.trae-cn/skills ~/.zcode/skills ~/.workbuddy-ai/skills; do
  rm -rf "$D/dctmcu-asm" && cp -r "$SRC" "$D/dctmcu-asm"
done
```

### 后续同步（扩展规则变更时）
1. 在本项目 `npm run compile`
2. 把 `out/*.js` 四个 checker 重新拷到 skill 的 `scripts/checkers/`
3. 若新增/改动指令集或规则，同步更新 `references/*.md`
4. 重跑 skill-creator 校验 + 端到端测试
5. **不提交**，等用户发话

## 补充（2026-12-16 晚）：PDK checker 4 处修复 + 指令语义核对

### 背景
用户在 esl_tool（xn1320，老 PDK 工程）编译报错 `unexpected 'PIN_Buz'`，质疑"有 dctasm skill 为何还出语法错"。核对后：业务代码确实有 bug（删了 PIN_Buz 定义却留引用，已修），但 checker 也有 4 处真实缺陷，一并修复。

### 指令语义（据 `E:/IC/PDK/datasheet/PMS132, PMS132B datasheet_CN_V107_20230217.pdf` p.84-85）
- `not a`=1's complement，`neg a`=2's complement，两者 Z 受影响、**C 不变**。
- `not a; inc a` ≡ `neg a`（数值与标志位都一致）。NEG 在 xn1320/PMS132 合法，原工程也在用——不是语法错误。

### 改动（src/syntaxChecker.ts，已 npm run compile 同步到 skill）
1. `expandDefines` 加非字符串防御（原来 undefined 直接崩，整文件校验无法进行）。
2. `validateOperand` 认 `a`/`A` 累加器为合法（原来 `mov a,x` 全报"符号未定义"）。
3. `collectDefinesFromFile` 收集 `.ramadr` 块 byte/word 变量名。
4. include 正则 `#include` → `\s*#?include`（PADAUK 老工程普遍写无 `#` 的 `include "x.asm"`）。

### 效果
- 累加器误报：22 → 0（已验证）。
- 整文件校验不再崩，但老工程的 `/* */` 块注释、深层 include 符号仍会误报/漏收（见 references/pdk-pfs122.md 已知边界）。
- **结论：checker 是辅助，不能替代 FPPA IDE 真编译。**

### Git
本修改未提交（用户 Git 纪律）。`git status` 里 HXW/NY/syntaxes 的改动是本次任务前就有的用户改动，未碰。
