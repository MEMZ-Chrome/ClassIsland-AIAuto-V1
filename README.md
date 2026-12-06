<div align="center">

# <img src="https://raw.githubusercontent.com/MEMZ-Chrome/ClassIsland-AIAuto-V1/main/ClassIsland.Automation.V1/icon.png" width="36" height="36" align="absmiddle"/> IslandAgent

**ClassIsland 1.x 插件** · 作者：MEMZ-Chrome · [Bilibili](https://space.bilibili.com/1353783215)

开发不易，喜欢的话去点个关注吧~

</div>

---

给 ClassIsland 1.x 用的 AI 插件。接上一个 OpenAI 兼容的接口以后，打字就能让它改课表、改设置。

用 2.x 的请去 [ClassIsland-AIAuto](https://github.com/MEMZ-Chrome/ClassIsland-AIAuto)。两个版本的代码是分开的，因为 1.x 和 2.x 的档案结构差别不小：ID 一边是 string 一边是 Guid，时间一边是 DateTime 一边是 TimeSpan。之前试过用一套代码兼容两边，结果两边都难编译，后来就干脆拆成了两个仓库。

> 所有功能均已充分测试，但仍可能存在未覆盖的边缘情况，遇到问题欢迎提 Issue。

## 能干什么

最常用的是调课。可以问「今天第 3 节是什么」，也可以直接说「明天第 2 节换成化学」「周三下午都改自习」，它会改到当前档案里，临时调课和固定课表都能改。

设置也能这么改。主题、透明度、缩放、通知、上课时隐藏、时间偏移这些，说一句它就改好了，不用自己去设置里找。

手上只有课表照片的话，可以直接拖进对话窗口，它会读出科目和作息时间再帮你建好。这个功能要用支持识图的模型。txt、md、json、csv 这类文本文件也能拖进去。

它还有长期记忆。比如告诉它「化学老师是王老师」，之后的对话里它都会记得。它记了些什么，可以在设置页查看和修改。

对话窗口左边是会话列表，每个会话的记录分开保存，最多留最近 30 个。关掉窗口不会打断正在跑的任务，它会在后台继续做完；如果想在完成时收到提醒，可以在设置里打开系统通知。

## 安装

下载 `ClassIsland.Automation.V1.cipx`，在 ClassIsland 里直接安装，或者解压到 `Plugins/` 目录也行。

正式版会发在 [Releases](https://github.com/MEMZ-Chrome/ClassIsland-AIAuto-V1/releases) 里。还没发正式版的时候，可以去 [Actions](https://github.com/MEMZ-Chrome/ClassIsland-AIAuto-V1/actions) 里找最近一次成功的构建下载，不过要先登录 GitHub。

## 配置

装好以后打开「应用设置 → IslandAgent设置」。

1. 在「模型服务」里点「添加供应商」。「快速填充」里有几个常用的选项，选了只会填好地址，密钥还是要自己填：

   | 名称 | 地址 |
   | --- | --- |
   | DeepSeek | `https://api.deepseek.com` |
   | OpenRouter | `https://openrouter.ai/api/v1` |
   | 小米 MiMo | `https://api.xiaomimimo.com/v1` |
   | OpenAI | `https://api.openai.com/v1` |
   | 自建 Ollama | `http://localhost:11434/v1` |

   不在列表里的接口也能用，只要兼容 OpenAI 格式，自己填地址就行。地址末尾的 `/v1` 可以不写，请求失败时插件会自动补上再试一次。

2. 填好 API Key 后点「从接口获取」，把模型列表拉下来，勾上要用的模型。插件没有内置任何模型名，如果接口不支持列出模型，手动输入也可以。

3. 右键托盘图标，点「AI助手」，就可以开始对话了。

「高级偏好」里还能设置自定义提示词、长期记忆和会话相关的选项，以及每次提问最多连续调用几轮工具。轮数默认 8，可以设 1 到 50，设得越大，复杂的任务越容易做完，但 token 也用得越多。

## 模型能调用的工具

| 工具 | 作用 |
| --- | --- |
| `get_current_time` | 读系统时间、日期和星期，免得模型自己猜 |
| `get_profile_summary` | 看档案概况：有哪些科目、时间表、课表 |
| `get_schedule_details` | 看某张课表的具体内容，包括节次、科目、老师 |
| `upsert_subjects` | 添加或修改科目（简称、任课老师、是不是室外课） |
| `create_time_layout` | 新建或替换作息时间表 |
| `set_class_plan` | 设置某一天的固定课表 |
| `setup_temp_class_plan` | 临时调课，可以换一节，也可以换一整天 |
| `get_app_settings` / `update_app_settings` | 读取和修改 ClassIsland 的设置 |
| `get_plugin_settings` / `update_plugin_settings` | 读取和修改插件自己的设置，读取时不会返回密钥 |
| `navigate_app_page` | 打开 ClassIsland 的某个页面 |
| `update_memory` | 写入长期记忆，关掉长期记忆后这个工具就没了 |
| `execute_command` | 执行命令行命令，默认关闭 |

`execute_command` 只能你自己在「高级偏好 → 允许 AI 执行命令行命令」里打开，模型没法自己打开这个开关。打开之前先确认你信得过这个模型。

## 密码和 TOTP

设置页里存着 API Key，插件又装在教室大屏上，谁都能点开看。所以可以给设置页加个固定密码，或者绑定 TOTP 动态口令。

TOTP 要先输对一次验证码才会生效。生成密钥以后、验证通过以前，页面不会被锁上，这是故意这么做的：在教室里手机不一定在身边，要是一生成密钥就锁上，验证器又还没绑好，人就进不去设置页了。

API Key 和 TOTP 密钥写入磁盘前会加密。不过加密用的密钥是写死在程序里的，这样换电脑、冰点还原以后配置还能读出来，代价是它只能防止别人打开文件一眼看到密钥，算不上真正的保护。配置文件不要随便发给别人。

## 开源许可

MIT License
