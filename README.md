# 中国军棋 · 联机翻棋

单文件 HTML 联机翻棋游戏（无依赖，打开即玩）。

- 在线地址：https://ymxxuiu.github.io/junqi-lianji/
- 联机方式：一人「创建房间」得到 6 位房间码，另一人输入房间码加入；双方各看各的手机
- 联机通道：公网 MQTT（broker.emqx.io），不依赖任何私有服务器
- 昵称规则：只允许中文简体汉字；屏蔽辱骂、政治敏感、挑动性别对立的词
- 入口文件：`index.html`（GitHub Pages 根目录）

## 更新发布

```powershell
# 1. 确认工作区干净
git status

# 2. 提交并推送（Pages 会自动重建，约 1 分钟）
git add -A
git commit -m "更新说明"
git push
```

推送后刷新 https://ymxxuiu.github.io/junqi-lianji/ 即是最新版。
