<a id="ponytail-for-hermes-installed"></a>
# Ponytail for Hermes 安装完成

如果你安装时没有加 `--enable`，需要手动启用：

```bash
hermes plugins enable ponytail
```

启用后请重启 Hermes 或网关。

在共享网关中，请通过 Hermes 的斜杠命令访问控制把 `/ponytail` 限制给可信用户；运行模式是进程内状态。

命令：

- `/ponytail [lite|full|ultra|off]`
- `/ponytail-review [target]`
- `/ponytail-audit [target]`
- `/ponytail-debt`
- `/ponytail-gain`
- `/ponytail-help`

内置技能可以按 `ponytail:ponytail`、`ponytail:ponytail-review`、`ponytail:ponytail-audit`、`ponytail:ponytail-debt`、`ponytail:ponytail-gain` 和 `ponytail:ponytail-help` 的形式使用。
