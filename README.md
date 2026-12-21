# PINY · 拼豆图纸工作台

上传图片 → 自动生成带色号、坐标和用料清单的拼豆图纸。支持 9 套主流拼豆色卡（MARD、COCO、漫漫、优肯等）、8–200 格宽度、5 档匹配精度（标准 / 高 / 超高 / 64×64 / 极致）。

## 在线版

- 直接使用：<https://1369498924-create.github.io/>
- 下载页：<https://1369498924-create.github.io/download/>
- 安卓 APK 直链：<https://1369498924-create.github.io/PINY.apk>（v1.6.3）
- iPhone 桌面安装页：<https://1369498924-create.github.io/ios/>（需用 Safari 打开）

## 目录说明

| 路径 | 说明 |
| --- | --- |
| `index.html` | PINY 单文件网页应用（全部逻辑与色卡数据内联） |
| `PINY.apk` | 安卓版安装包（WebView 壳 + 本地保存桥，v1.6.3） |
| `ios/index.html` | iPhone 桌面安装引导页 |
| `ios/PINY.mobileconfig` | iOS 桌面书签描述文件（只含一个 WebClip 图标，指向本站在线版） |
| `download/index.html` | 下载汇总页（安卓 / iPhone 入口） |

## 说明

- 色卡色值为社区实测整理的近似值（MIT 许可，数据来源 [HansBug/pindou-color-data](https://github.com/HansBug/pindou-color-data)），不同批次、光线、屏幕会有色差，请以手上实物豆为准。
- 所有图片处理都在浏览器或手机本地完成，不上传任何服务器。