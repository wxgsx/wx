<div align="center">
  <h3>万象</h3>
  <p>Android 应用多开与免 Root Xposed</p>
  <p><strong>简体中文</strong> · <a href="README.en.md">English</a></p>
  <p>
    <a href="https://github.com/wxgsx/wx/releases/latest">下载插件版</a> ·
    <a href="https://github.com/wxgsx/wx/releases">全部版本与多开版</a> ·
    <a href="https://github.com/wxgsx/wx/issues">问题反馈</a>
  </p>
  <p>Android 11 及以上 · arm64-v8a</p>
</div>

### 版本选择

万象提供两个版本，可按使用需求选择。

| 版本           | 适用场景                 | 安装包                  |
| -------------- | ------------------------ | ----------------------- |
| **万象插件版** | 免 Root 使用 Xposed 模块 | `wx-release-plugin.apk` |
| **万象多开版** | 管理应用分身与多开实例   | `wx-release-multi.apk`  |

### 功能概览

- **应用管理**：从手机应用列表或 APK 添加应用，管理权限、停止或更新应用，支持导出应用、分享应用，并添加桌面快捷方式。
- **Xposed 模块**：插件版支持在容器内导入和管理模块，为模块选择作用域。
- **外观设置**：支持浅色、深色、自定配色与壁纸，可切换双列卡片或三列网格。
- **运行工具**：提供后台运行设置、启动加速、机型模拟及日志管理。启动加速需连接并授权 Shizuku。

### 界面预览

点击图片可查看原图。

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
<summary>查看更多界面：模块、应用管理、工具与主题</summary>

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

示例应用、插件及数据仅用于展示，实际界面以下载版本为准。

### 开始使用

1. 前往 [Releases](https://github.com/wxgsx/wx/releases)，根据版本标题下载对应 APK，并按系统提示安装。
2. 打开万象，通过“添加应用”导入手机应用或 APK，即可管理和启动应用。
3. 如需使用 Xposed 模块，请参阅下方的[授权与模块](#授权与模块)。

### 授权与模块

插件版的 Xposed 功能需授权。关注微信公众号 **智能中的人工**，发送“万象”，即可免费获取授权码，用于使用 Xposed 功能。Xposed 模块作者可提供可核验的开发者证明，申请开发权限。

从应用列表或 APK 导入 Xposed 模块，开启模块并选择作用域，保存后重启对应应用生效。模块是否适用取决于模块自身、目标应用及系统环境。

### 开发规划

后续按以下优先级持续完善：

1. [ ] 提高应用运行稳定性，完善免 Root 环境兼容，减少应用误判。
2. [ ] 完善应用登录、视频播放及横竖屏切换兼容性。
3. [ ] 完善 Xposed 模块兼容性与插件加载稳定性。

已完成：

- [x] 分享应用：通过系统分享面板分享应用安装包。
- [x] 导出应用：将应用安装包导出到万象保存目录。

### 联系与反馈

- **免费授权**：关注微信公众号 **智能中的人工**，发送“万象”，免费获取 Xposed 功能授权码。
- **交流**：[Telegram 群组](https://t.me/+8Avg-F53X6QzNmQ1)。
- **问题反馈**：[GitHub Issues](https://github.com/wxgsx/wx/issues)。请提供万象版本、Android 版本、手机型号及复现步骤，上传日志前请去除个人信息。

<a href="images/wxgzh.jpg">
  <img src="images/wxgzh.jpg" alt="微信公众号：智能中的人工" width="160" />
</a>
