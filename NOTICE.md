# NOTICE · 版权、许可与第三方声明

> 适用范围：本仓库发布的可执行文件及其内置资源。

## 一、本项目

**© 2026 chisenin。按 [PolyForm Noncommercial License 1.0.0](LICENSE) 授权。**

```
Required Notice: Copyright 2026 chisenin (https://github.com/chisenin/hgvd-downloader-releases)
```

> PolyForm Noncommercial **不是 OSI 定义的开源许可**（它限制商业用途），
> 本项目属于「源码可用（source-available）」。需要商用请先联系作者单独授权。

运行主链路为作者独立编写：不包含任何第三方账号体系、加密服务或商业客户端代码；
**不包含任何账号凭据**（凭据只存在使用者本机 `%USERPROFILE%\.hgv_tool\`）。

## 二、内置的第三方二进制（ffmpeg / ffprobe）

发行物里内置了 ffmpeg / ffprobe，用于格式转封装与成品时长校验。
它们**不是本项目代码的一部分**，各自保留原作者的版权与许可：

| 组件 | 来源 | 许可 |
|---|---|---|
| `ffmpeg.exe` | `@ffmpeg-installer/win32-x64` 4.1.0 | ffmpeg 项目按其编译选项提供，随附 GPL-2.0-or-later |
| `ffprobe.exe` | `@ffprobe-installer/win32-x64` 4.1.0 | 同上 |

- 上游项目：<https://ffmpeg.org/>
- 许可说明：<https://ffmpeg.org/legal.html>（GPL / LGPL 全文见 <https://www.gnu.org/licenses/>）
- 内置形态：构建时压缩后作为资源嵌入，首次启动解压到本机缓存，以**独立可执行文件**形式调用
  （未修改、未静态链接、未与本项目代码混编）。构建使用官方预编译包，未改动编译选项。
- GPL 合规：对应源码可从上面的上游地址取得。

## 三、随产物分发的托管运行时与界面框架

| 组件 | 许可 | 形态 |
|---|---|---|
| Avalonia 11（含 Fluent 主题） | MIT | 编译进产物 |
| .NET 8 运行时 | MIT | 自包含发布时打进产物 |

版权归 .NET Foundation / Avalonia 项目及其贡献者。

> ★ PolyForm Noncommercial **只覆盖本项目自己的代码**。第三方组件仍按各自许可；
> 本项目的「非商用」限制不改变、也不替代 GPL / MIT 的义务。

## 四、内容权利与使用边界

- **下载内容的权利不因本软件改变**：版权仍归原作者与平台所有。
- 只处理使用者**自己已购买、已开通、有权访问与保存**的内容
  （已购课程、体验营、公开课、自己账号的收藏夹）。
- **下载得到的内容**仅供个人学习、备份与离线观看；不得传播、转售、公开发布或用于商业用途。
- 加密内容使用服务端下发给本机播放器的密钥，按官方播放器同一套规则处理。
- 请看完及时删除。因使用本软件产生的账号风险、版权纠纷或其他后果，由使用者自行承担。

## 五、商标与平台名称

文中出现的「红果」「兴趣岛」「MuMu」等名称与标识，版权及商标权归各自权利人所有。
提及这些名称**仅为说明互操作对象**，不表示与任何平台存在合作、授权或背书关系。
