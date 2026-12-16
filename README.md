ClerkGuard — 脑叶公司「文职保护」Mod
让各部门的文职不再受到任何伤害。

功能
- 免疫红、白、黑、蓝全部伤害，生命值（HP）与精神值（SP）始终保持满值
- 不会恐慌（原版文职减员的最大来源）
- 不会被异常或事件直接处决（`Die()` / `OnDie()` 对文职无效）
- 每帧兜底：即使有脚本绕过伤害入口直接改 HP / SP，下一帧也会回满
- 只作用于文职，不影响员工、异想体与游戏难度
- 歌唱机（Singing Machine）的歌声不会再吸引文职，避免它因“被吸引者没死”而卡住
- 霍克玛核心抑制的“灯锤战士”是临时生成的假文职，已排除在保护之外，原机制不受影响

安装
1. 确保已安装 Lobotomy Mod Manager（LMM）（或任意带 BaseMod 加载器的环境）。
2. 下载 `dist/ClerkGuard_v1.0.0.zip`（本仓库 `dist/` 目录，或 Releases 页面附件）。
3. 解压后把 `ClerkGuard` 文件夹放到 `LobotomyCorp_Data\BaseMods\` 下，最终结构为：
   `LobotomyCorp_Data\BaseMods\ClerkGuard\ClerkGuard.dll` + `Info\`
4. 启动游戏，模组列表中出现 **ClerkGuard** 即为加载成功；进入任意一天后生效，旧存档无需重开。
5. 卸载：删除 `BaseMods\ClerkGuard` 文件夹，或在 LMM 中取消勾选。

> 如果 LMM 列表里暂时看不到它：点一次刷新/重扫，或直接看 `BaseMods\ClerkGuard` 文件夹；游戏本身会自动加载未列入列表的模组目录。
