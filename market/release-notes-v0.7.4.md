# v0.7.4 — 设置页文件信息

## 新增

- 设置 →「会话分组」新增「分组文件」行
- 「打开分组文件」按钮：把当前浏览器保存的分组数据以 JSON 打开到新标签页，无法打开新标签时回退为下载
- 按钮旁显示分组 JSON 的实际字节大小
- 新增主插件文件列表：`client.js`、`index.js`、`package.json`、`cordis.patch.yml`、中英文 locale 文件的大小与合计
- 仅统计主插件，不包含 `dsh-session-groups-data`

## 修复

- 恢复 Host 端删除会话实现；此前清理数据代码时误删了 `deleteSessionTree`，会导致删除接口运行时报错

## 说明

- 分组数据仍保存在浏览器 localStorage；「分组文件」是当前数据的 JSON 快照，不是磁盘上的持久文件
- 主插件文件大小由新增 Host 接口 `/dsh-session-groups-bridge/files` 读取
- 升级后需要完整重启一次 DSH Host 才能加载新接口
