# MochiTree

一棵挂着 64 只麻薯青蛙的 3D 圣诞树，长在北极圈上的罗瓦涅米圣诞小镇。单文件 HTML，打开即进镇。

[![GitHub stars](https://img.shields.io/github/stars/xjsbx8/mochi-tree?style=flat-square&labelColor=0b0b0d&color=e6cfa3)](https://github.com/xjsbx8/mochi-tree/stargazers)
[![License](https://img.shields.io/badge/license-MIT-e6cfa3?style=flat-square&labelColor=0b0b0d)](LICENSE)

![MochiTree](docs/cover.jpg)

## 亮点

- **北极圈圣诞小镇**：罗瓦涅米 Napapiiri 66°32′N，积雪广场、圣诞老人办公室、木屋集市、红邮筒、驯鹿雪橇、围红围巾的小白狗与红腹灰雀。
- **小镇导演坞**：顶部胶囊一键巡游 8 个机位——圣诞广场、圣诞老人办公室、复古雪地旅行车、热红酒市集、北极圈红邮筒、驯鹿与滑雪麻薯、篝火斜顶木棚、红围巾小白狗。
- **64 只麻薯青蛙**：9 帧 360° 转台贴图 + 流变着色器，每只都有独立的呼吸、挤压与回弹。
- **双场景切换**：按 `V` 或点右上角图标，一键在圣诞小镇与艺术展厅（极光穹顶 + 镜面湖）之间切换；按 `T` 开启电影感小镇巡游。
- **可玩**：挤料出麻薯、多米诺人浪、派对模式、寄圣诞信；射线拾取可直接戳肚子、拎起、拖拽。
- **配色坞与铭牌**：左侧色板实时换装，左下角镌刻当前釉色、摆动幅度与小场景名，一键自动演奏。
- **中英切换**：右上角 EN / 中 一键切换，铭牌、提示、文案整站跟随。
- **纯图标界面**：全站靠光影、图标与 Web Audio 合成的拟音和钢片琴说话。

## 从抖音来的朋友

- 直接用电脑浏览器打开 **https://xjsbx8.github.io/mochi-tree/**（或本地打开 `index.html`）就能玩，不用注册、不装任何东西。
- 打开就是圣诞小镇，顶部胶囊可以逐个机位巡游小镇；按 `V` 切到艺术展厅，再按一次回小镇。
- 拖动画面转视角，滚轮缩放，点麻薯肚子会陷下去，按住可以拎起来。
- 手机端 3D 负载较重，建议用电脑看全效果。
- 喜欢的话，点一下右上角的猫头图标（GitHub Star），或仓库右上角的 **Star**——这棵树能不能长到更多人的时间线里，就靠这一下。

如果它让你多停了两秒，欢迎顺手 [点个 Star](https://github.com/xjsbx8/mochi-tree/stargazers)。

## 运行

```bash
python3 -m http.server 8080   # 打开 http://localhost:8080
```

首次加载需联网取 three.js、MediaPipe、canvas-confetti 三个 CDN 资源。

## 技术

three.js r128 · Canvas 2D 转台图集 · 自定义 GLSL · Web Audio · MediaPipe Hands

## 致谢

这个项目在抖音被许多博主自发录屏、讲解、转发，才从一个人的深夜练习变成这么多人看到的一棵树。谢谢每一位愿意花几十秒把它拍下来、配上一句「这也太好看了」的人——你们的自来水，比任何投放都管用。

也谢谢每一个点进来、戳了麻薯肚子、又把链接丢给朋友的人。

如果你在抖音、小红书或 B 站发过相关内容，欢迎开个 Issue 留下链接，我会把致谢名单补到这里。

## License

MIT