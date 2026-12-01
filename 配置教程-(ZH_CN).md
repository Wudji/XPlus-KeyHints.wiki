## 配置文件

启动一次 Minecraft 后，将在实例中创建这些示例文件。编辑文件后重新打开教程即可让更改生效。

```text
config/xplus_keyhint/
├── tutorial.json
├── lang/
│   ├── en_us.json
│   └── zh_cn.json
└── media/
```

你可以将你自己想要展示的图片和 GIF 放入 `media/`。

## 图片与 GIF 大小限制

- 静态图片的宽 × 高最多为 **4,194,304 像素**，例如 `2048 × 2048`。
- GIF 的画布宽 × 高同样不得超过 **4,194,304 像素**。GIF 最多 **600 帧**，且画布宽 × 画布高 × 帧数不得超过 **24,000,000 像素**。即使某帧只更新了局部，也按完整画布计算。

| GIF 分辨率 | 最大帧数 |
|---|---:|
| 480 × 270 | 185 |
| 640 × 360 | 104 |
| 1280 × 720 | 26 |
| 1920 × 1080 | 11 |

模组按解码后的像素数设限，文件体积没有单独的 MB 上限。预览支持任意宽高比，等比缩放并居中显示，完整保留画面。

## tutorial.json

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `developerId` | String | Minecraft 玩家名称，匹配时不区分大小写。该玩家每次进入世界时都会看到教程。留空则使用正常的首次进入行为。该功能用于整合包开发者进行测试。 |
| `defaultLanguage` | String | 回退语言文件名，不带 `.json`。默认为 `en_us`。 |
| `pages` | 页面对象数组 | 至少一个页面。数组顺序即教程中显示的页面顺序。 |

### 页面字段

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `name` | String | 页面的字面标题，也是 `nameKey` 的回退值。 |
| `nameKey` | String | 可选，用于语言文件中页面标题的键。 |
| `hints` | 提示对象数组 | 按显示顺序排列的提示。 |

### 提示字段

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `binding` | String | 由 Minecraft 或其他 Fabric 模组注册的动作 ID，例如 `key.jump`。教程会读取玩家当前为该动作设置的按键。 |
| `keys` | 字符串数组 | 手动提示的固定按键。与 `binding` 一起使用时，这些是除当前绑定外额外显示的按键。 |
| `name` | String | 字面动作名称。对于已注册的动作，可以在教程中替换游戏的动作名称。 |
| `nameKey` | String | 可选，用于动作名称的翻译键。 |
| `description` | String | 字面动作描述。 |
| `descriptionKey` | String | 可选，用于动作描述的翻译键。 |
| `preview` | String | 可选的图片或 GIF 路径。使用相对于 `media/` 的文件路径或带命名空间的资源 ID。 |

对于固定按键提示，`["K"]`、`["Ctrl", "K"]` 和 `["Ctrl+K"]` 都是有效形式。你也可以使用 Minecraft 按键 ID，例如 `["key.keyboard.left.control", "key.keyboard.k"]`。组合会将其所有按键一起显示。

## 配置教程

### 1. 添加已注册的动作

添加一个 `binding` 设置为动作 ID 的提示。例如，`key.sprint` 会跟随玩家在“控制”中对疾跑键所做的任何更改。添加 `name` 和 `description` 可以在教程中为该动作提供不同的名称和描述。

如果你不知道动作 ID，请在 Mod Menu 中打开模组的调试页面，选择 **Start Listening**，然后在游戏中按下按键。返回调试页面即可读取已注册的动作 ID。

### 2. 描述未注册的快捷键

对于未出现在 Minecraft 按键绑定中的快捷键，使用 `keys`。例如，`["Ctrl", "K"]` 可以描述一个组合键提示。添加其动作名称和描述。

调试页面还会显示物理按键 ID。点击事件行即可复制其按键 ID 或组合，然后将其作为字符串粘贴到 `keys` 数组中。

### 3. 添加演示

为提示添加 `preview` 字段。对于位于 `config/xplus_keyhint/media/shaders.gif` 的本地文件，使用 `"preview": "shaders.gif"`。当你悬停在按键或其提示卡片上时，演示会出现。

以下资源 ID 可以直接使用。

| 动作 | 资源 ID |
| --- | --- |
| 跳跃 | `xplus_keyhints:media/jump.gif` |
| 疾跑 | `xplus_keyhints:media/sprint.gif` |
| 打开物品栏 | `xplus_keyhints:media/inventory.png` |
| 打开聊天 | `xplus_keyhints:media/chat.gif` |

要为现有配置添加疾跑和聊天预览，请为 `binding` 设置为 `key.sprint` 和 `key.chat` 的提示添加相应的 `preview` 字段。

### 4. 配置示例

此示例创建两个页面：**Movement** 和 **Other controls**。它使用玩家当前的疾跑和打开聊天绑定，以及一个用于切换着色器的固定快捷键（仅作示例）。

#### 1. 设置页面和提示

将以下示例保存为 `config/xplus_keyhint/tutorial.json`。要调整现有教程，请将你想要的页面对象复制到其 `pages` 数组中。数组顺序决定哪个页面先显示。

```json
{
  "developerId": "",
  "defaultLanguage": "en_us",
  "pages": [
    {
      "nameKey": "page.movement",
      "name": "Movement",
      "hints": [
        {
          "binding": "key.sprint",
          "name": "Sprint",
          "description": "Sprint while moving forward.",
          "preview": "xplus_keyhints:media/sprint.gif"
        }
      ]
    },
    {
      "name": "Other controls",
      "hints": [
        {
          "binding": "key.chat",
          "name": "Open Chat",
          "description": "Open the chat input.",
          "preview": "xplus_keyhints:media/chat.gif"
        },
        {
          "keys": ["Ctrl", "K"],
          "nameKey": "shaders.name",
          "descriptionKey": "shaders.description",
          "preview": "shaders.gif"
        }
      ]
    }
  ]
}
```

在此示例中，空的 `developerId` 使用正常的首次进入行为。玩家完成或跳过教程后，教程将不再自动打开。

| 提示 | 其按键来源 | 其预览来源 |
| --- | --- | --- |
| **Sprint** | `key.sprint` 读取玩家当前的疾跑绑定。如果玩家将其重新绑定为 `R`，重新打开教程时会高亮 `R`。 | 内置的 `sprint.gif`。 |
| **Open Chat** | `key.chat` 读取玩家当前的打开聊天绑定。 | 内置的 `chat.gif`。 |
| **Toggle Shaders** | `keys` 数组显示 `Ctrl + K`。编辑该数组以匹配你的着色器模组使用的快捷键。 | 将你的录制文件放在 `config/xplus_keyhint/media/shaders.gif`。 |

#### 2. 添加显示文本

将以下条目添加到 `config/xplus_keyhint/lang/en_us.json`。如果该文件已包含翻译，请将这三个条目合并到其现有 JSON 对象中。

```json
{
  "page.movement": "Movement",
  "shaders.name": "Toggle Shaders",
  "shaders.description": "Switch the shader effect on or off."
}
```

`page.movement` 条目提供第一个页面的标题。`shaders.name` 和 `shaders.description` 条目提供着色器提示上的文本。要翻译它们，你可以创建例如 `lang/fr_fr.json` 的文件，并使用相同的翻译键值配以法语文本。如果当前语言缺少某个翻译文本，模组会尝试从 `defaultLanguage` 指定的 `en_us` 中获取，然后使用 `tutorial.json` 中的字面文本（如果可用）。没有配置名称的已注册提示会使用游戏的动作名称。