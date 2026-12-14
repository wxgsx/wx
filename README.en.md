<div align="center">
  <h3>Wanxiang 万象</h3>
  <p>Android app virtualization, multiple app instances and rootless Xposed</p>
  <p><a href="README.md">简体中文</a> · <strong>English</strong></p>
  <p>
    <a href="https://github.com/wxgsx/wx/releases/latest">Download Plugin Edition</a> ·
    <a href="https://github.com/wxgsx/wx/releases">All releases &amp; Multi-instance Edition</a> ·
    <a href="https://github.com/wxgsx/wx/issues">Report an issue</a>
  </p>
  <p>Android 11 or later · arm64-v8a</p>
</div>

### Choose an edition

**Wanxiang supports only 64-bit apps.**

| Edition                    | Use case                                  | APK                     |
| -------------------------- | ----------------------------------------- | ----------------------- |
| **Plugin Edition**         | Use Xposed modules without root           | `wx-release-plugin.apk` |
| **Multi-instance Edition** | Manage cloned apps and multiple instances | `wx-release-multi.apk`  |

### Features

- **App management**: Add apps from the device's app list or an APK. Manage permissions, stop or update apps,
  export or share app packages, and create home screen shortcuts.
- **Xposed modules**: Import and manage modules inside the container, and select their scopes in the Plugin Edition.
- **Appearance**: Choose light, dark, or custom colors and wallpapers, with a two-column card layout or a three-column grid.
- **Tools**: Background settings, startup acceleration, device model simulation, and log management.
  Startup acceleration requires Shizuku to be connected and authorized.

### Interface preview

Select an image to view it at full size.

<table>
  <tr>
    <th width="50%">Plugin Edition</th>
    <th width="50%">Multi-instance Edition</th>
  </tr>
  <tr>
    <td>
      <a href="images/01-advanced-overview.png">
        <img src="images/01-advanced-overview.png" alt="Plugin Edition app overview" width="360" />
      </a>
    </td>
    <td>
      <a href="images/01-multi-overview.png">
        <img src="images/01-multi-overview.png" alt="Multi-instance Edition app overview" width="360" />
      </a>
    </td>
  </tr>
</table>

<details>
<summary>More views: modules, app management, tools, and themes</summary>

<table>
  <tr>
    <th width="50%">Modules and scopes</th>
    <th width="50%">App management</th>
  </tr>
  <tr>
    <td>
      <a href="images/02-advanced-plugins.png">
        <img src="images/02-advanced-plugins.png" alt="Xposed modules and scope settings" width="360" />
      </a>
    </td>
    <td>
      <a href="images/02-multi-clones.png">
        <img src="images/02-multi-clones.png" alt="Cloned apps and management" width="360" />
      </a>
    </td>
  </tr>
  <tr>
    <th>Tools</th>
    <th>Themes</th>
  </tr>
  <tr>
    <td>
      <a href="images/03-advanced-hub.png">
        <img src="images/03-advanced-hub.png" alt="Tools and runtime settings" width="360" />
      </a>
    </td>
    <td>
      <a href="images/03-multi-themes.png">
        <img src="images/03-multi-themes.png" alt="Theme and appearance settings" width="360" />
      </a>
    </td>
  </tr>
</table>

</details>

Example apps, modules, and data are shown for illustration. The interface may vary with the downloaded version.

### Get started

1. Visit [Releases](https://github.com/wxgsx/wx/releases), download the APK for your chosen edition,
   and follow your device's installation prompts.
2. Open Wanxiang and use “添加应用” (Add app) to import an installed app or an APK,
   then manage and launch it from Wanxiang.
3. To use Xposed modules, see [Authorization and modules](#authorization-and-modules) below.

### Authorization and modules

To request a Plugin Edition Xposed license code, send **万象** to the WeChat official account **智能中的人工**.
You will receive the code **within 24 hours**. Please activate it promptly.

<a href="images/wxgzh.jpg">
  <img src="images/wxgzh.jpg" alt="WeChat official account: 智能中的人工" width="160" />
</a>

Xposed module authors may apply for developer access by providing verifiable proof of their developer status.

Import an Xposed module from the app list or an APK, enable it, and select its scope.
Save the settings and restart the target app to apply them.
Module compatibility depends on the module, target app, and system environment.

### Development roadmap

Ongoing improvements, in priority order:

1. [ ] Improve app stability.
2. [ ] Improve Xposed module compatibility and plugin loading stability.

Completed:

- [x] Share apps: Share app packages through the system share sheet.
- [x] Export apps: Save app packages to Wanxiang's export directory.

### Contact and feedback

Wanxiang is still in early development. If an app is unsupported, you can ask the developer to add support.

Use **[GitHub Issues](https://github.com/wxgsx/wx/issues)** or **[Telegram](https://t.me/+8Avg-F53X6QzNmQ1)** for feedback and requests.
**Please avoid sending support requests to the WeChat official account.**
