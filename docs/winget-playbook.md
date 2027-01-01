# winget 上架实战手册

> 面向 ErgeMD、ErgeHash 及以后每个产品：照着做就能把自己的 Windows 应用上架到 [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs)，让用户一行命令安装与升级。
>
> 全部素材来自 AI Vault 的真实上架经历：[microsoft/winget-pkgs#515132](https://github.com/microsoft/winget-pkgs/pull/515132)（`ErgeAIA.AIVault` 0.7.12，2027-01-01 合并）。命令默认在 PowerShell 里执行；Git Bash 的坑见第 5 节。

---

## 1. 前置条件

| 条件 | 说明 | 怎么做 |
| ---- | ---- | ---- |
| GitHub 账号 | 提交 PR、签名 CLA 都用同一个本人账号 | 在 PR 评论区用**本账号**评论 `@microsoft-github-policy-service agree` 即完成 Microsoft CLA；**每个 GitHub 账号只需签一次**，以后所有 winget PR 免签。机器人会检查评论者是不是 PR 作者本人，代发无效 |
| 安装包公网可下载 | 必须是任何人可匿名下载的直链，通常是 GitHub Release 资产 | 例如 `https://github.com/ErgeAIA/updates-dist/releases/download/aivault-v0.7.12/AI-Vault_0.7.12_x64-setup.exe`；网盘链接、需登录才能下载的地址不行 |
| 单文件安装器 | winget 拉取的是一个安装器文件，并校验它的 SHA256 | NSIS（Nullsoft）/ MSI / Inno Setup 等主流安装器都支持；Tauri 默认的 NSIS `setup.exe` 对应 `InstallerType: nullsoft` |
| 每次发版跟一版清单 | winget 不会自己发现新版本 | 每发一个新版本，在 winget-pkgs 提一版更新 PR（一版一 PR，见第 6 节） |
| 仓库门槛 | winget **没有** star 数门槛，公开或私有源码项目都能上架（只需安装包与元数据公开可查） | 对照：Scoop Extras 有「广为人知（约 100 stars / 50 forks）」门槛，私有仓项目直接被关（PR #19987）；Chocolatey 需先 Discussion 后 issue 才可提 PR |

---

## 2. 清单结构

一个版本由 **4 个 YAML 文件**组成，放在 `manifests/<首字母小写>/<Publisher>/<Product>/<Version>/` 下。AI Vault 0.7.12 合入后的落点是：

```
manifests/e/ErgeAIA/AIVault/0.7.12/
├── ErgeAIA.AIVault.yaml                  # version：标识 + 版本 + 默认语言（4 行核心字段）
├── ErgeAIA.AIVault.installer.yaml        # installer：安装器类型、范围、静默参数、下载地址、哈希
├── ErgeAIA.AIVault.locale.en-US.yaml     # defaultLocale：默认语言的商店展示信息
└── ErgeAIA.AIVault.locale.zh-CN.yaml     # locale：简体中文展示信息（可选但推荐）
```

四个文件的**原文**见文末附录（逐字取自合并后的 `main` 分支，未改写）。字段怎么填：

| 文件 | 字段 | 怎么填（以 AI Vault 为例） | 注意 |
| ---- | ---- | ---- | ---- |
| version | `PackageIdentifier` | `ErgeAIA.AIVault`（`发布者.产品`，四文件必须完全一致） | 定下来后别改，用户靠它 `install` / `upgrade` |
| version | `PackageVersion` | `0.7.12`（纯点分数字版本，与 Release 版本号一致，不带 `v`） | 四文件一致，且等于产品当前最新发布版 |
| version | `DefaultLocale` | `en-US`（必须指向存在的 locale 文件） | **必填** |
| version | `ManifestVersion` | `1.28.0`（与 schema 版本一致） | 四文件一致 |
| installer | `InstallerLocale` | `en-US` | |
| installer | `InstallerType` | `nullsoft`（Tauri/NSIS `setup.exe` 用这个） | 填错会导致静默参数或卸载识别失败 |
| installer | `Scope` | `user`（当前用户安装，写入 `HKCU`，不需要管理员） | 与真实安装行为一致 |
| installer | `InstallModes` | `interactive` / `silent` / `silentWithProgress` | 三档都列出 |
| installer | `InstallerSwitches` | `Silent: /S`、`SilentWithProgress: /S`（NSIS 的静默开关） | |
| installer | `UpgradeBehavior` | `install`（新版直接覆盖安装） | |
| installer | `Installers[].Architecture` | `x64` | 只上架了 x64 就只写 x64 |
| installer | `Installers[].InstallerUrl` | Release 资产的完整直链，版本号与 `PackageVersion` 对应 | 校验通过前先自己 `curl -L` 确认 200 |
| installer | `Installers[].InstallerSha256` | 自己下载该资产算出来的 SHA256（64 位小写十六进制） | 见第 3 节，**不许抄别处** |
| installer | `Installers[].AppsAndFeaturesEntries` | **只写 `DisplayName` + `Publisher`** | **不要写 `DisplayVersion`**：与 `PackageVersion` 相同时会被自动化检查要求删除（见第 5 节） |
| installer | `Installers[].RequireExplicitUpgrade` | 自带更新器的应用（Tauri updater 等）设 `true` | 让 `winget upgrade --all` 跳过它，避免与应用内自动更新双升级；用户仍可显式 `winget upgrade ErgeAIA.AIVault` |
| locale.en-US | `PackageLocale` | `en-US`；`ManifestType: defaultLocale` | 默认语言文件 |
| locale.en-US | `Publisher` / `PublisherUrl` | `ErgeAIA` / `https://ergeaia.github.io/` | 只写公开信息 |
| locale.en-US | `PackageName` / `PackageUrl` | `AI Vault` / `https://ergeaia.github.io/aivault-site/` | 公开官网 |
| locale.en-US | `License` | `Proprietary` | |
| locale.en-US | `ShortDescription` | 一句话英文简介 | |
| locale.en-US | `Moniker` | `aivault`（唯一别名，`winget install aivault` 可命中） | 只在默认 locale 写 |
| locale.en-US | `Tags` | `ai` `vault` `skills` `prompts` `mcp` `local-first` | |
| locale.zh-CN | `PackageLocale` | `zh-CN`；`ManifestType: locale` | 中文展示信息，无需 `Moniker` |
| locale.zh-CN | 其余展示字段 | 与英文文件同结构，中文简介与标签 | `AppsAndFeaturesEntries` 不在 locale 里 |

> 新产品上架时把 `ErgeAIA.AIVault` 换成自己的 `Publisher.Product`、`AIVault` 目录换成产品名；模板里的注释行是 AI Vault 当时留下的，照抄前看一眼第 7 节。

---

## 3. 哈希与校验

### 3.1 自己下载并算哈希

```bash
# Git Bash（Windows 上用 PowerShell 也可：Get-FileHash -Algorithm SHA256 <文件>）
curl -L -o AI-Vault_0.7.12_x64-setup.exe \
  https://github.com/ErgeAIA/updates-dist/releases/download/aivault-v0.7.12/AI-Vault_0.7.12_x64-setup.exe
sha256sum AI-Vault_0.7.12_x64-setup.exe
# 实测：ce2480fa82bc6292bd2e5194e25fca555464dfbd7a1983e87dd8277e422c0242
```

要点：

- **哈希只信自己从 Release 下载、自己算出来的值**，不抄网盘、更新清单、旧 PR 或聊天里的数字（本手册与模板里的 `ce2480...` 仅对应 0.7.12 这一个文件，新版本必须重算）。
- 算出的值必须与 `InstallerSha256` 完全一致；不一致 PR 验证会失败，也可能说明资产被替换。
- 如果产品发版时已生成 `SHA256SUMS`，两者应一致（AI Vault 的 0.7.12 实测一致）。

### 3.2 本地校验（提交前必做）

在 Windows PowerShell 里，把 4 个文件放进同一目录 `<目录>`：

```powershell
winget validate --manifest <目录>
# 期望：Manifest validation succeeded，且 0 警告

winget show --manifest <目录>
# 核对：Version 是当前最新版；InstallerUrl 指向该版本资产；InstallerSha256 与本地算出的一致；InstallerType/Scope/UpgradeBehavior 符合预期
```

`winget validate` 出现任何警告都先改掉再提交（AI Vault 最终版验证通过、无警告）。

### 3.3 与真实安装的 ARP 项对齐

`AppsAndFeaturesEntries` 必须与用户机器上「应用和功能 / 设置 → 应用」里看到的条目一致，否则 winget 识别不到自己装的版本或升级错乱：

1. 本机真实安装一次该版本的 `setup.exe`；
2. 查当前用户注册表卸载项（`Scope: user` 落在 `HKCU`）：
   `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\<名>`
3. 核对 `DisplayName` = `AI Vault`、`Publisher` = `ErgeAIA`，与 `AppsAndFeaturesEntries` 逐字一致（大小写、空格都算）；
4. `DisplayVersion` 若与 `PackageVersion` 相同就不要写进清单（见第 5 节）。

---

## 4. 提交与流程

### 4.1 Fork 与写入（winget-pkgs 是大仓，别整仓克隆）

`microsoft/winget-pkgs` 体积很大，建议用 GitHub Contents API 逐文件写进自己的 fork：

```powershell
# 1) fork（已有 fork 可跳过）
gh repo fork microsoft/winget-pkgs --clone=false

# 2) 取 fork 的默认分支名（通常是 master）
gh repo view ErgeAIA/winget-pkgs --json defaultBranchRef --jq .defaultBranchRef.name

# 3) 逐文件上传：用 PowerShell 读本地文件 → Base64 → PUT contents API
$branch = "ergeaia-aivault-0.7.12"     # 分支名自拟；新包可沿用 PR 分支再推
$owner  = "ErgeAIA"
$dir    = "manifests/e/ErgeAIA/AIVault/0.7.12"
$local  = "C:\path\to\manifest-dir"   # 放 4 个 yaml 的目录
$repo   = "microsoft/winget-pkgs"     # 若 fork 尚未建分支，先基于 fork 默认分支建 ref，或让 API 带 branch 自动建
foreach ($f in "ErgeAIA.AIVault.yaml","ErgeAIA.AIVault.installer.yaml","ErgeAIA.AIVault.locale.en-US.yaml","ErgeAIA.AIVault.locale.zh-CN.yaml") {
  $b64 = [Convert]::ToBase64String([IO.File]::ReadAllBytes((Join-Path $local $f)))
  $payload = @{ message = "New package: ErgeAIA.AIVault version 0.7.12 ($f)"; content = $b64; branch = $branch } | ConvertTo-Json -Compress
  $payload | gh api -X PUT "repos/$owner/winget-pkgs/contents/$dir/$f" --input - | Out-Null
}
```

> 若 fork 里还没有这个分支：先在 fork 上建一个指向默认分支 HEAD 的分支（`gh api -X POST repos/<owner>/winget-pkgs/git/refs -f ref=refs/heads/<branch> -f sha=<默认分支 HEAD sha>`），再跑上面的循环。每个文件一次 commit 是正常的——AI Vault 首次提交也是 4 个文件 4 条 commit，winget 会 squash 合并。

**更新已有包（第二版起）**：目录换成新版本号，4 个文件里的 `PackageVersion`、`InstallerUrl`、`InstallerSha256` 全换新；**不要改旧版本目录**。可以直接在同一个 PR 分支上继续提交并改 PR 标题与正文（AI Vault 就是这么从 0.7.10 升到 0.7.11 再升到 0.7.12 的），也可以每个版本单开 PR。一版一 PR，旧版 PR 合入后新版本必须另提。

### 4.2 PR 标题与正文

标题固定格式：

```
New package: ErgeAIA.AIVault version 0.7.12
```

正文模板（基于 #515132 实际正文整理，去掉具体值即通用）：

```markdown
## New package

- PackageIdentifier: `ErgeAIA.<Product>`
- Version: `X.Y.Z`
- Installer: `<InstallerUrl 完整直链>`
- SHA256: `<自己算的 SHA256>` (also published as `SHA256SUMS` on the same release)
- InstallerType: `nullsoft` (NSIS 3 Unicode; silent `/S`; per-user install)

Notes: the Windows installer is not Authenticode-signed; integrity is provided by the published SHA256. The app ships its own Tauri updater, so `RequireExplicitUpgrade: true` is set to avoid double upgrades with `winget upgrade --all`.
```

说明：

- **未做 Authenticode 代码签名**要在正文明确说出来，并说明完整性由发布 SHA256 保证（AI Vault 免费软件策略，未买证书）。
- **自带更新器**（Tauri updater 等）要说明并设 `RequireExplicitUpgrade: true`，避免 `winget upgrade --all` 与应用内更新同时升级。
- 更新已有包时正文写清「从哪个版本升到哪个版本、改了什么、新哈希」。

创建 PR（用 head 分支指向 fork）：

```powershell
gh pr create --repo microsoft/winget-pkgs --head "ErgeAIA:ergeaia-aivault-0.7.12" `
  --title "New package: ErgeAIA.AIVault version 0.7.12" --body-file pr-body.md
```

### 4.3 标签含义

| 标签 | 含义 | 你要做什么 |
| ---- | ---- | ---- |
| `New-Package` | 新包（首次上架）PR | 无；等验证与审核 |
| `Validation-Completed` | 清单格式/结构机器校验跑完 | 无 |
| `Azure-Pipeline-Passed` | Azure Pipeline 验证通过 | 无；若被 unlabel 说明重跑了验证 |
| `Needs-CLA` | 还没签 Microsoft CLA | 用**本人账号**评论 `@microsoft-github-policy-service agree`，之后该标签消失 |
| `Needs-Author-Feedback` | 需要作者处理，**也可能只是排队状态**，机器人消息不一定带具体要求 | 先在 PR 里逐条找维护者评论；没有具体意见就不催、不 @ 志愿者 |
| `Needs-Attention` | 维护者/自动化要求作者处理 | 按评论改并回复 |
| `Moderator-Approved` | 社区版主审核通过，随后自动合并 | 无；AI Vault 在合并前约 40 秒拿到此标签 |

### 4.4 志愿者审核与真实时间线

winget-pkgs 靠社区志愿者人工审核，仓库常年 **8000+ open PR**，排队是常态。AI Vault 实测时间线（取自 #515132 时间线，UTC）：

| 时间 | 事件 |
| ---- | ---- |
| 2026-12-23 09:32 | 开 PR `New package: ErgeAIA.AIVault version 0.7.10` |
| 2026-12-23 09:32–10:17 | 机器人挂 `Needs-CLA`；随后出现 `New-Package`、`Validation-Completed`、`Azure-Pipeline-Passed`；作者本人评论 `@microsoft-github-policy-service agree` 签 CLA，`Needs-CLA` 摘掉；期间也出现 `Needs-Author-Feedback`、`Needs-Attention`（未见附带具体修改意见） |
| 2026-12-27 13:13 | 作者把清单升到当时最新发布 **0.7.11**（0.7.10 已过时）；旧标签被清空并重新验证，13:15 重新打上 `New-Package`，13:54 再次 `Azure-Pipeline-Passed` + `Validation-Completed` |
| 2026-12-27 17:32 | 当天又发布 0.7.12，作者把同一 PR 再升到 **0.7.12**；18:14 验证再次通过 |
| 2026-12-30 22:55 | 维护者 stephengillie 的确定性自动化检查（**build 1861**）评论：`DisplayVersion` 与 `PackageVersion` 相同「不推荐，应删除 `DisplayVersion`」 |
| 2026-12-31 13:00 | 作者删掉 `DisplayVersion: 0.7.12`（commit `af333fc6`，+0/−1），本地 `winget validate` 通过 |
| 2026-12-31 16:05–20:04 | 重新打上 `New-Package`、`Azure-Pipeline-Passed`、`Validation-Completed` |
| 2027-01-01 06:46 | `Moderator-Approved` |
| 2027-01-01 06:47:14 | **合并**（merge commit `a7f473160b026931c083531ef0157a48131608ff`） |

**合计 9 天**（2026-12-23 → 2027-01-01）。预期管理：从提交到合并留出一到两周；期间产品发新版是常态，见第 5 节。

### 4.5 合并之后：索引传播

合并后 winget 客户端不是立刻能搜到，索引同步需要数小时：

```powershell
winget source update
winget search ErgeAIA.AIVault     # 命中 ErgeAIA.AIVault，版本应为清单版本
```

数小时内没命中不要当成失败，过几小时再跑一次同两条命令。

---

## 5. 本次真实踩坑与维护者反馈

1. **清单版本永远要跟产品当前最新发布版**
   - 现象：PR 最初按 0.7.10 提；等待期间产品先后发布 0.7.11、0.7.12，旧清单已过时。维护者审核时只认「当前最新版」。
   - 正确做法：每发一版就把 4 个文件升到最新版并 push，PR 标题/正文同步改；**新包 PR 直接带提交当时的最新版**，别拿旧版本开题。AI Vault 从 0.7.10 → 0.7.11 → 0.7.12 共升了两次才合入。

2. **`AppsAndFeaturesEntries` 不要写 `DisplayVersion`**
   - 现象：`DisplayVersion: 0.7.12` 与 `PackageVersion: 0.7.12` 相同，维护者 stephengillie 的自动化检查（build 1861，2026-12-30）反馈：*This manifest uses the same values for `DisplayVersion` and `PackageVersion`. This is not recommended, and the `DisplayVersion` should be removed.*
   - 正确做法：`AppsAndFeaturesEntries` 只留 `DisplayName` 与 `Publisher`，删掉整行 `DisplayVersion`。删除后仍保留 `InstallerUrl`、`InstallerSha256`、`RequireExplicitUpgrade`。

3. **`Needs-Author-Feedback` 可能只是排队状态**
   - 现象：该标签在 CLA 签完前后就出现了，机器人评论只是「check-in policies require a moderator to approve PRs from the community」的模板，并没有具体修改要求。
   - 正确做法：先看有没有维护者的具体评论；没有就耐心等。不要因此反复催、不要 @ 志愿者（会给审核者添噪音）。

4. **重新推送会清空旧标签并重跑验证（正常）**
   - 现象：每次把分支推上新版本，`New-Package`、`Validation-Completed`、`Azure-Pipeline-Passed`、`Needs-*` 会被机器人摘掉，一小时内到数小时内（实测 0.7.11 约 42 分钟、0.7.12 约 44 分钟、删 `DisplayVersion` 后约 3 小时）重新跑验证并重新贴标签。
   - 正确做法：推送后等机器人重新贴标签即可，不需要重新开 PR，也不代表之前出错。

5. **Microsoft CLA 评论必须本人账号发**
   - 现象：PR 一开就有机器人提示未签 CLA；机器人校验评论者的 GitHub actor 身份。
   - 正确做法：由 PR 作者本人账号评论 `@microsoft-github-policy-service agree`。实测从评论到 `Needs-CLA` 被摘掉约 1 分钟。一个账号签一次，全仓库通用。

6. **Git Bash 会吞掉 `/verify`、`/agree` 这类 `/` 开头的参数**
   - 现象：在 Git Bash（MSYS）里传 `/verify`、`/agree`，被自动路径转换成 `C:/Program Files/Git/verify` 之类的 Windows 路径，命令发出去的是错的参数。
   - 正确做法：含 `/` 参数的 winget / bots 命令在 PowerShell 或 cmd 里跑；非要 Git Bash 就加 `MSYS_NO_PATHCONV=1`。同理，评论里写 `@microsoft-github-policy-service agree` 不要带多余斜杠参数。

7. **未做 Authenticode 签名要主动说明**
   - 现象：免费软件未购买代码签名证书，安装器 `setup.exe` 无 Authenticode 签名；审核者与用户都会关心来源可信性。
   - 正确做法：PR 正文明确写 *the Windows installer is not Authenticode-signed; integrity is provided by the published SHA256*，清单里填自算 SHA256；同时 README/官网保持哈希可查。

8. **自带更新器的应用要设 `RequireExplicitUpgrade: true`**
   - 现象：AI Vault 自带 Tauri updater，若 winget 的 `upgrade --all` 也参与升级，会出现两条升级路径互相覆盖。
   - 正确做法：`RequireExplicitUpgrade: true`，让 `--all` 跳过它；用户想用 winget 时显式执行 `winget upgrade ErgeAIA.AIVault`，或继续用应用内自动更新。

9. **合并不是终点：`winget upgrade` 不会自动跟着发新版走**
   - 现象：这次合入的是 0.7.12，而产品随后已发布 0.7.13；`winget upgrade` 只认清单里最新版本，不会因为 GitHub Release 出了新版就自动生效。
   - 正确做法：**每发一版，另提一版更新 PR（一版一 PR）**。目前（2027-01-01）winget 上最新可装版本是 0.7.12，0.7.13 的 winget 清单尚未提交，待补（见第 8 节）。

10. **对照其他 Windows 分发渠道**
    - Scoop Extras：要求「广为人知」（约 100 stars / 50 forks），私有仓项目直接被关（PR #19987 被关）。
    - Chocolatey：需先发 Discussion、再开 issue，之后才允许提 PR，流程更长。
    - winget：**没有 star 门槛**，公开或私有源码项目都能上架，前提是安装包与元数据公开可下载。资源有限时优先 winget。

---

## 6. 发版后的固定动作清单

产品每次发布新版本（GitHub Release 资产上传完、`SHA256SUMS` 生成后）：

- [ ] **(a) 更新 winget 清单 PR**：升级 4 个文件的 `PackageVersion`；`InstallerUrl` 换新版本资产直链；重新 `curl -L` 下载并 `sha256sum` 得到新 `InstallerSha256`；若产品名/图标等未变，其余字段原样保留；`winget validate --manifest <目录>` 0 警告、`winget show --manifest <目录>` 核对版本/URL/哈希；push 并更新 PR 标题/正文（新版本包可新开 PR）。**一版一 PR，旧版本目录不要改。**
- [ ] **(b) 标注获取渠道**：在 CHANGELOG / 官网 / 本仓 README 写明 `winget install <PackageIdentifier>` 与 `winget upgrade <PackageIdentifier>`；同时保留 Releases 直链下载作为「第一时间拿最新版」的渠道，并说明 winget 清单由社区仓库维护、通常比 Releases 慢一点。
- [ ] **(c) 合并后数小时核验**：`winget source update` → `winget search <PackageIdentifier>` 命中；`winget show <PackageIdentifier>` 版本、哈希与清单一致；有条件的真机跑一次 `winget install` 与 `winget upgrade <PackageIdentifier>`。

---

## 7. 脱敏与合规提示

- 清单 4 个文件与 PR 正文**只写公开信息**：产品名（`AI Vault`）、发布者（`ErgeAIA`）、官网与公开仓 URL（`https://ergeaia.github.io/...`）、`License`（`Proprietary`）、公开 Release 资产直链与哈希。
- **不要写进公开清单/PR**：私有仓地址或仓库名、个人邮箱、本机路径（`C:\Users\...`、本机用户名）、token / 密钥、内部脚本或构建产物路径。
- 开源项目上架前先审一遍 README、发布说明、清单注释里有没有私人信息（如提交邮箱、私有仓引用、本机截图路径），先清理再提交。
- **本次模板的已知瑕疵（待 Owner 处置）**：合并后的 `ErgeAIA.AIVault.installer.yaml` 顶部注释含「资产名规则来自私有仓 release.yml」这样的内部表述，虽未泄露地址，但属于内部信息。本手册附录按要求保留 PR 合并后的原文；以后新产品模板请删掉这两行注释、只在公开文档描述资产命名规则；下次更新 AI Vault 清单时可顺手把注释清理为纯公开表述。
- winget 是公开社区仓库，PR 评论区所有人可见：CLA 评论只发规定的 `@microsoft-github-policy-service agree`，不在评论里贴无关个人信息。

---

## 8. 待补项

- **0.7.13 的 winget 更新清单尚未提交**：截至 2027-01-01，winget 上最新版本为 0.7.12；AI Vault README 最新版为 v0.7.13。按第 6 节 (a) 另提一版更新 PR。
- **ErgeMD / ErgeHash**：本手册是通用流程，尚未实际上架；首次上架时把产品对应的 `InstallerType`（是否为 NSIS、是否有自带更新器）按第 3.3 节真机 ARP 结果填入。
- **Authenticode 签名**：未来若购买证书，清单字段与 PR 说明可去掉「未签名」备注，并评估是否去掉 `RequireExplicitUpgrade`（仍取决于是否保留自带更新器）。

---

## 附录：AI Vault 0.7.12 合并后清单原文（模板）

来源：[microsoft/winget-pkgs#515132](https://github.com/microsoft/winget-pkgs/pull/515132)，合并提交 `a7f473160b026931c083531ef0157a48131608ff`，路径 `manifests/e/ErgeAIA/AIVault/0.7.12/`，取自合并后的 `main` 分支（2027-01-01 经 GitHub Contents API 读取）。以下四份为原文，未改写。

### `ErgeAIA.AIVault.yaml`

```yaml
# yaml-language-server: $schema=https://aka.ms/winget-manifest.version.1.28.0.schema.json
# 来源：https://learn.microsoft.com/en-us/windows/package-manager/package/manifest?tabs=minschema（查阅 2026-12-20）
# 提交路径：winget-pkgs/manifests/e/ErgeAIA/AIVault/0.7.12/
PackageIdentifier: ErgeAIA.AIVault
PackageVersion: 0.7.12
DefaultLocale: en-US
ManifestType: version
ManifestVersion: 1.28.0
```

### `ErgeAIA.AIVault.installer.yaml`

```yaml
# yaml-language-server: $schema=https://aka.ms/winget-manifest.installer.1.28.0.schema.json
# InstallerUrl / 资产名规则来自私有仓 release.yml：
#   Release tag = aivault-v<VER>，Windows 资产固定为 AI-Vault_<VER>_x64-setup.exe
# InstallerSha256 取自 Release 资产 SHA256SUMS（aivault-v0.7.12）。
PackageIdentifier: ErgeAIA.AIVault
PackageVersion: 0.7.12
InstallerLocale: en-US
InstallerType: nullsoft
Scope: user
InstallModes:
  - interactive
  - silent
  - silentWithProgress
InstallerSwitches:
  Silent: /S
  SilentWithProgress: /S
UpgradeBehavior: install
Installers:
  - Architecture: x64
    InstallerUrl: https://github.com/ErgeAIA/updates-dist/releases/download/aivault-v0.7.12/AI-Vault_0.7.12_x64-setup.exe
    InstallerSha256: ce2480fa82bc6292bd2e5194e25fca555464dfbd7a1983e87dd8277e422c0242
    AppsAndFeaturesEntries:
      - DisplayName: AI Vault
        Publisher: ErgeAIA
    RequireExplicitUpgrade: true
ManifestType: installer
ManifestVersion: 1.28.0
```

### `ErgeAIA.AIVault.locale.en-US.yaml`

```yaml
# yaml-language-server: $schema=https://aka.ms/winget-manifest.defaultLocale.1.28.0.schema.json
PackageIdentifier: ErgeAIA.AIVault
PackageVersion: 0.7.12
PackageLocale: en-US
Publisher: ErgeAIA
PublisherUrl: https://ergeaia.github.io/
PackageName: AI Vault
PackageUrl: https://ergeaia.github.io/aivault-site/
License: Proprietary
ShortDescription: Local-first AI creator workspace for managing skills, prompts, MCP servers, workflows and models.
Moniker: aivault
Tags:
  - ai
  - vault
  - skills
  - prompts
  - mcp
  - local-first
ManifestType: defaultLocale
ManifestVersion: 1.28.0
```

### `ErgeAIA.AIVault.locale.zh-CN.yaml`

```yaml
# yaml-language-server: $schema=https://aka.ms/winget-manifest.locale.1.28.0.schema.json
PackageIdentifier: ErgeAIA.AIVault
PackageVersion: 0.7.12
PackageLocale: zh-CN
Publisher: ErgeAIA
PublisherUrl: https://ergeaia.github.io/
PackageName: AI Vault
PackageUrl: https://ergeaia.github.io/aivault-site/
License: Proprietary
ShortDescription: 本地优先的 AI 创作者工作台，统一管理 Skill、Prompt、MCP、工作流与模型。
Tags:
  - ai
  - vault
  - skills
  - prompts
  - mcp
  - local-first
ManifestType: locale
ManifestVersion: 1.28.0
```