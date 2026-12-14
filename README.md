<div align="center">
  <h1>万象 Wanxiang</h1>
  <p>Android 应用虚拟化与多开，支持免 Root 使用 Xposed 模块</p>
  <p>
    <a href="#下载与安装">下载与安装</a> ·
    <a href="#授权与模块">授权与模块</a> ·
    <a href="#界面预览">界面预览</a> ·
    <a href="#联系与反馈">联系与反馈</a> ·
    <a href="README.en.md">English</a>
  </p>
</div>

## 下载与安装

需要 Android 11 及以上系统（arm64-v8a）。**仅支持 64 位应用，不支持 32 位应用。**

| 版本 | 适用场景 | 安装包 |
| --- | --- | --- |
| [插件版](https://github.com/wxgsx/wx/releases/latest) | 多开应用，免 Root 使用 Xposed 模块 | `wx-release-plugin.apk` |
| [多开版](https://github.com/wxgsx/wx/releases) | 只需多开和管理应用 | `wx-release-multi.apk` |

1. 点击上表中的版本名称，下载对应的 APK，按系统提示安装。
2. 打开万象，点击“添加应用”，从手机应用列表或 APK 导入应用。
3. 在万象首页点击应用图标即可启动。

## 功能概览

- **应用管理**　管理权限，停止或更新应用，导出或分享安装包，添加桌面快捷方式。
- **插件模块**　在插件版中导入和管理 Xposed 模块，为每个模块选择作用域。
- **外观设置**　切换浅色或深色主题，自定义配色与壁纸，选择双列卡片或三列网格。
- **运行工具**　设置后台运行和启动加速，模拟机型，管理日志。

## 授权与模块

### 获取授权码

关注微信公众号 **智能中的人工** 发送“**万象**”获取插件版授权码。授权码将在 **24 小时内** 发出，收到后请及时激活。

<a href="images/wxgzh.jpg">
  <img src="images/wxgzh.jpg" alt="微信公众号「智能中的人工」二维码" width="160" />
</a>

### 启用模块

1. 在插件版中，从应用列表或 APK 导入 Xposed 模块。
2. 开启模块，在作用域中选择要使用该模块的应用。
3. 保存设置，重启所选应用。

模块兼容性取决于模块本身、目标应用及系统环境。Xposed 模块作者可提供可核验的开发者证明，申请开发权限。

## 界面预览

点击图片可查看原图。示例应用、插件及数据仅用于展示，实际界面以下载版本为准。

<table>
  <tr>
    <th width="50%">万象插件版</th>
    <th width="50%">万象多开版</th>
  </tr>
  <tr>
    <td>
      <a href="images/01-advanced-overview.png">
        <img src="images/01-advanced-overview.png" alt="插件版应用总览" width="360" />
      </a>
    </td>
    <td>
      <a href="images/01-multi-overview.png">
        <img src="images/01-multi-overview.png" alt="多开版应用总览" width="360" />
      </a>
    </td>
  </tr>
</table>

<details>
<summary>展开查看插件与作用域、应用管理、中枢工具和主题配色</summary>

<table>
  <tr>
    <th width="50%">插件与作用域</th>
    <th width="50%">应用管理</th>
  </tr>
  <tr>
    <td>
      <a href="images/02-advanced-plugins.png">
        <img src="images/02-advanced-plugins.png" alt="插件与作用域管理" width="360" />
      </a>
    </td>
    <td>
      <a href="images/02-multi-clones.png">
        <img src="images/02-multi-clones.png" alt="应用分身与管理" width="360" />
      </a>
    </td>
  </tr>
  <tr>
    <th>中枢工具</th>
    <th>主题配色</th>
  </tr>
  <tr>
    <td>
      <a href="images/03-advanced-hub.png">
        <img src="images/03-advanced-hub.png" alt="中枢工具与运行设置" width="360" />
      </a>
    </td>
    <td>
      <a href="images/03-multi-themes.png">
        <img src="images/03-multi-themes.png" alt="主题与外观设置" width="360" />
      </a>
    </td>
  </tr>
</table>

</details>

## 开发规划

- [ ] 提高应用运行稳定性。
- [ ] 改善 Xposed 模块兼容性，提高插件加载稳定性。
- [x] 通过系统分享面板分享应用安装包。
- [x] 将应用安装包导出到万象保存目录。

## 联系与反馈

万象仍处于早期阶段。如需反馈问题或申请应用适配，请前往 [GitHub Issues](https://github.com/wxgsx/wx/issues) 或加入 [Telegram 群](https://t.me/+8Avg-F53X6QzNmQ1)。

**请勿通过公众号私信反馈问题。**
