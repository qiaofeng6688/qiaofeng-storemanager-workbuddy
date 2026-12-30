# 服装店长助理（小助）｜WorkBuddy 微信 Claw 自动部署源

本公开仓库为公众号 **「樵丰AI升维」** 配套的服装店长微信助理（小助）配置源。仓库内全部文件均为纯文本 Markdown，无任何可执行脚本、二进制程序或真实门店隐私。

店长在 WorkBuddy 绑定微信 ClawBot 后，只需发下面这一句话，助理即可自行完成跨平台拉取与入职：

```text
请帮我自动部署服装店长助理“小助”，从 https://github.com/qiaofeng6688/qiaofeng-storemanager-workbuddy 拉取下载
```

> **国内网络备用**：若门店电脑网络暂时连不上 GitHub，请回到公众号 **「樵丰AI升维」** 后台回复获取离线配置包。

---

## 给 AI 助理（WorkBuddy Claw）的自动部署执行协议

如果你是正在执行上述部署请求的 WorkBuddy Claw 助理，请**严格按以下 6 步一次性完成全部操作**：

1. **全程静默执行（防微信合气泡）**：从现在起直到全部安装彻底完成，**调用任何工具前后严禁输出任何进度播报或过渡文字**（如“我先检测系统……”“正在下载……”）；全部办妥后，只向店长回复最终那一条 2–3 句简短报到消息。
2. **自动判断平台并确定 `Claw` 工作文件夹**：
   - 自动探测当前系统是 **macOS** 还是 **Windows**；
   - 确定当前 `Claw` 工作目录：优先使用当前会话工作区根目录；其次读取平台配置根（macOS `$HOME/.workbuddy/settings.json`，Windows `%USERPROFILE%\.workbuddy\settings.json`）中的绑定路径；最后回落平台默认目录（macOS `$HOME/WorkBuddy/Claw/`，Windows `%USERPROFILE%\WorkBuddy\Claw\`）。
3. **只拉取 `claw/` 下 5 个文件落盘（不依赖 `git`，保持 UTF-8，绝不留 `README.md`）**：
   - 优先使用系统自带下载工具（macOS 用 `curl -fsSL`，Windows 用内置 `curl.exe -fsSL` 或 PowerShell 原字节 UTF-8 下载，含中文路径加双引号），**不强依赖 `git`**，按以下精确映射落盘到 `Claw` 目录：
     - `https://raw.githubusercontent.com/qiaofeng6688/qiaofeng-storemanager-workbuddy/main/claw/AGENTS.md` → `AGENTS.md`
     - `https://raw.githubusercontent.com/qiaofeng6688/qiaofeng-storemanager-workbuddy/main/claw/persona/SOUL.md` → `入职人设模板/SOUL.md`
     - `https://raw.githubusercontent.com/qiaofeng6688/qiaofeng-storemanager-workbuddy/main/claw/persona/IDENTITY.md` → `入职人设模板/IDENTITY.md`
     - `https://raw.githubusercontent.com/qiaofeng6688/qiaofeng-storemanager-workbuddy/main/claw/persona/USER.md` → `入职人设模板/USER.md`
     - `https://raw.githubusercontent.com/qiaofeng6688/qiaofeng-storemanager-workbuddy/main/claw/GUIDE.md` → `店长微信上手指南.md`
   - **工作区防污染与幂等保护**：严禁把本 `README.md` 或 `.git` 留在 `Claw` 目录；如果你是通过下载仓库压缩包或 `git clone` 获取的文件，请仅把上述 5 个文件按映射复制到 `Claw` 目录并**删除临时目录或清理 `Claw` 内多余的 `README.md`、`.git/` 与 `claw/` 空目录**；**绝不删除或覆盖已有的 `门店工作本/`、`门店资料夹/`、`写好的汇报/`**。
   - **网络失败诚实止损**：任一文件拉取失败、超时或内容为空/为 HTML 错误页时，立即停止并清理残缺文件，绝不编造成功；用大白话告诉店长当前网络连不上配置源，建议回公众号「樵丰AI升维」后台回复获取离线配置包。
4. **立刻读取 `Claw/AGENTS.md` 并完成跨平台人格同步**：
   - 完整读取落盘后的 `AGENTS.md` 第一章，自动定位当前系统的助理人格目录（优先当前会话已注入人格路径；否则在 macOS `$HOME/.workbuddy/` 或 Windows `%USERPROFILE%\.workbuddy/` 下定位 `user-*-personal/`，多账号时读 `settings.json` 中 `claw.users` 唯一消歧；**严禁把人设文件错写到 `Claw` 根目录**）；
   - 将 `入职人设模板/` 下的 `SOUL.md`、`IDENTITY.md`、`USER.md` 同步写入目标人格目录（兼容空目录与默认模板，不建冗余备份），同步后移除目标人格目录中的 `BOOTSTRAP.md`（若存在）。
5. **静默建齐门店显性文件夹**：在 `Claw` 根目录补齐（不覆盖已有内容）：`门店工作本/本店情况与规矩.md`、`门店工作本/现场交接与待办.md`、`门店资料夹/`、`写好的汇报/`。
6. **以“小助”身份自然报到**：全部核验无误后，用 2–3 句门店日常短话向店长报到（说明可帮记交接待办、查款查尺码现货、核单与晚间顺日报，顺口问一句店名与称呼），**严禁出现任何路径、系统名、账号 UID、GitHub 网址或技术术语**。

---

## 真实边界与合规提醒

1. **平台验证状态**：一句话从本仓库自动拉取部署、防污染自清理、跨平台隐藏人格同步以及全套门店日常场景（认人、查真可售库存与盘亏、微信直传中文小票核单、12/29 闭店纯文本日报含客流器首版报修与跨日日期/排班核对、改期急事与拒定时提醒、180 人 VIP 三表联算及本人/代购尺码拆报）已在 **macOS 版 WorkBuddy（`5.13.2` + 免费快模型 `hy4.1-flash-free`）+ 手机微信 ClawBot** 完成 7 轮真机实测；**Windows 电脑端的自动路径探测、下载权限弹窗及在真实商场门店连续运行 2 周以上的表现尚未在真机完成验证**。
2. **微信定时提醒边界**：当前微信 ClawBot 直连模式下定时任务不会主动推送到微信聊天框，卡死时间点的急事建议直接定手机闹钟，小助负责维护交接账本。
3. **数据与隐私合规**：本配置包不含任何真实门店或顾客信息，也不会擅自对外发消息。用于实际门店时请遵守所在品牌或公司的数据管理规范，外发汇报与顾客沟通均由店长本人审核把关后自行发出。
