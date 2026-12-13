<div align="center">
  <h3>Wanxiang</h3>
  <p>Multiple app instances and root-free Xposed on Android</p>
  <p><a href="README.md">简体中文</a> · <strong>English</strong></p>
  <p>
    <a href="https://github.com/wxgsx/wx/releases/latest">Download Plugin Edition</a> ·
    <a href="https://github.com/wxgsx/wx/releases">All releases &amp; Multi-instance Edition</a> ·
    <a href="https://github.com/wxgsx/wx/issues">Report an issue</a>
  </p>
  <p>Android 11 or later · arm64-v8a</p>
</div>

### Choose an edition

Both editions exclude 32-bit-only apps from the app list and block APK imports for those apps.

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

When a new stable release of your edition is available on GitHub, you must install it to keep using Wanxiang.
Tapping Cancel closes Wanxiang.

### Authorization and modules

Xposed features in the Plugin Edition require authorization.
Xposed module authors may apply for developer access by providing verifiable proof of their developer status.

Import an Xposed module from the app list or an APK, enable it, and select its scope.
Save the settings and restart the target app to apply them.
Module compatibility depends on the module, target app, and system environment.

### Maintenance fees and purchases

The Wanxiang app is free. Fees cover software maintenance only. App compatibility requests from paying users receive priority.

The **launch price is CNY 66 per year** (CNY 5.50 per month), saving CNY 33 off the regular annual price of CNY 99.
You can also pay CNY 12 monthly or CNY 28 quarterly.

Before you buy, try the apps and features you need to make sure Wanxiang meets your needs.
To buy a license code, join the [Telegram group](https://t.me/+MDUfeJF7jDg4ZjY1) and contact the developer there.
**License codes are digital products and are non-refundable.**

### Development roadmap

Ongoing improvements, in priority order:

1. [ ] Improve app stability.
2. [ ] Improve Xposed module compatibility and plugin loading stability.

Completed:

- [x] Share apps: Share app packages through the system share sheet.
- [x] Export apps: Save app packages to Wanxiang's export directory.

### Contact and feedback

If an app in Wanxiang misbehaves, report it on [GitHub Issues](https://github.com/wxgsx/wx/issues)
or join the [Telegram group](https://t.me/+MDUfeJF7jDg4ZjY1) for help.
Include your Wanxiang version, Android version, device model, and steps to reproduce.
Remove personal information before uploading logs.

You can also follow the WeChat official account **智能中的人工**.

<a href="images/wxgzh.jpg">
  <img src="images/wxgzh.jpg" alt="WeChat official account: 智能中的人工" width="160" />
</a>
