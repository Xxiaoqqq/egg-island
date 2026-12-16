# 纯蛋蛋和依依 · 逛蛋岛

[横屏登岛](https://xxiaoqqq.github.io/dunhao-opening-demo/egg-island/?v=11&full=1)

带着纯蛋蛋和依依去音乐房听歌，到换装房试衣服，去美食房吃点心，再去演出台看一场演出。

这里保存的是蛋岛 V11 的独立静态版本。上面的游玩链接仍由原来的 GitHub Pages 目录发布，两个仓库的改动不会自动同步。个人添加的照片和记忆保存在当前浏览器中，不包含在仓库里。

## 在本机运行

在仓库根目录执行以下命令，然后打开 [本地蛋岛](http://127.0.0.1:8080/)。

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

## 文件说明

- `index.html` 是实际入口，包含打包后的页面逻辑。单独编辑 `game.js` 不会更新入口。
- `sw.js` 管理缓存。更新资源时请同时更新对应的校验值和缓存版本。
- 本项目为非官方粉丝作品。素材说明见 [credits.txt](credits.txt)，字体许可见 [font-license.txt](font-license.txt)。
