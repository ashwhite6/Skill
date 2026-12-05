# 个人工作风格（user-style / Ash）

同一份规则，两个使用方式。唯一维护源是 [skills/user-style/SKILL.md](skills/user-style/SKILL.md)，配套参考资料在同一目录。工具或模型的可用性以实际运行环境为准。

- **插件**：把本目录作为插件根，包含两个兼容 manifest 与 `skills/`。
- **独立 Skill**：只安装 `skills/user-style/`。不要同时安装插件和独立副本来重复加载相同规则。
- **从 Ash 迁移**：保留旧项目卡于私有工作区。如需继续用旧名，令别名只指向已启用的 `user-style`，不维护第二套规则。

发布时更新版本、确认两份 manifest 与实际包一致，检查从干净包加载和代表场景。只发布通用规则与合成示例，不将私有项目材料加入仓库。
