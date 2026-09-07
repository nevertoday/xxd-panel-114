<div align="center">

# XXD Panel 114｜复古粉彩手账涂鸦

把照片理解后，重构成带纸张呼吸感的粉彩手绘拼贴

<strong>简体中文</strong> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ar.md">العربية</a>

</div>

## 样张展示

**16:9 左右双联样张**

| sample-05 | sample-06 |
|---|---|
| ![XXD Panel 114 16:9 左右样张 05](assets/examples/sample-05.png) | ![XXD Panel 114 16:9 左右样张 06](assets/examples/sample-06.png) |
| ![XXD Panel 114 16:9 左右样张 07](assets/examples/sample-07.png) | ![XXD Panel 114 16:9 左右样张 08](assets/examples/sample-08.png) |

**3:4 上下双联样张**

| sample-09 | sample-10 |
|---|---|
| ![XXD Panel 114 3:4 上下样张 09](assets/examples/sample-09.png) | ![XXD Panel 114 3:4 上下样张 10](assets/examples/sample-10.png) |
| ![XXD Panel 114 3:4 上下样张 11](assets/examples/sample-11.png) | ![XXD Panel 114 3:4 上下样张 12](assets/examples/sample-12.png) |

样张素材来自不同原始参考图，按参考目录隔离选取并由本 Panel 逐张独立单轮生成：05–08 为原图在左、设计在右，09–12 为原图在上、设计在下；两种布局均严格 50:50。全部样张使用基于当前照片内容生成的英文智能文案，图像尺寸、格式与基础元数据均已验证，并已清理 AI 元数据。

## 适用场景与解决的问题

当照片需要用于海报、封面、社交内容、壁纸或独立出版物时，Panel 114 先理解照片最值得被记住的核心主题、主体关系、结构走势、情绪气氛与视觉隐喻，再将其转译为复古纸张肌理的粉彩手绘涂鸦插画。它解决了逐物转绘导致的呆板、画面填满导致的窒息、数字感过强以及复古配色灰脏的问题。

## 原始提示词 · 五种语言

[简体中文](references/original-prompt/zh-CN.md) · [English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

中文文件逐字保存本项目的原始提示词，并且是运行时唯一的创作与审美权威；其他四个版本是完整、忠实的阅读译文，不会反过来改写生图提示词。

**关键词：** 手绘涂鸦 · 材料拼贴 · 粉彩蜡笔 · 牛皮纸／再生纸／手工纸肌理 · 小尺度章印 · 有意识留白 · 复古打字机式微排版

## 快速判断：Panel 114 适合你吗？

| 你关心的问题 | 这套风格的回答 |
|---|---|
| 想保留照片身份，又不想逐物照搬？ | 先理解主题、关系、走势、情绪与隐喻，再以少量结构和记忆点重组。 |
| 想要手账感而不是儿童插画？ | 不规整手绘线、干涩粉彩颗粒、真实纸张肌理与克制排版共同建立独立出版物气质。 |
| 担心画面太满？ | 小尺度章印与大面积有意识留白形成呼吸、空间、停顿和不对称平衡。 |

## 它如何把照片变成成品

```text
理解核心主题与关系 → 删除无关细节 → 提炼结构走势与视觉记忆点 → 用手绘涂鸦、纸片与粉彩蜡笔重组 → 以纸张颗粒、章印尺度、有意识留白和打字机式微文字完成海报
```

## 成品中最容易识别的特点

- 现实照片与下方设计属于同一张完整画布；`top-bottom` 与 `left-right` 比较均严格 50:50，不增加第三带。
- 下方以牛皮纸、再生纸或手工纸般的真实纹理为基础，保留轻微颗粒，降低数字感。
- 线条故意不规整，色块边缘干涩，像蜡笔、粉笔或色铅笔轻轻涂出的痕迹；主体和少量辅助元素像贴纸、纸片或符号一样围绕叙事重组。
- 主体保持小尺度章印，大面积留白是主动的构成语言，与正负形、疏密、聚散和不对称共同形成呼吸感。
- 文字只作少量编辑性介入，使用小型、克制、略带机械感和轻微错位的复古打字机式字体，不堆叠商业标题。

## 完整能力与边界

支持四种模式、普通比例与准确像素、模型文案／准确文案／无文字、目录批量，以及连贯或独立四端壁纸。输入目录会递归扫描常见位图，先报告数量，再一次解析共享设置；每张源图独立生成，所有 PNG 直接放进同一个新任务目录，不创建来源或模式子目录。默认一次生成完整画布，禁止把生成的中间图、样张或其他 Panel 成品再次送入模型；`compose_panel.py` 只作最终无损尺寸／分区校准或审计，不能创造或重绘设计。

## 文字与语言

需要文字时必须明确指定语言或地区；`prompt` 遵循原始提示词的小量复古打字机式文字逻辑，`exact` 逐字使用用户文案，`none` 禁止字母、数字、Logo 与伪文字。Skill 不预写标题，也不从人物、地点或文件名猜测语言。

## 四种输出模式

- `top-bottom`：现实照片在上，Panel 114 设计在下，严格各占 50%。
- `left-right`：现实照片在左，设计在右，严格各占 50%，不会旋转成上下结构。
- `design-only`：整张画布只呈现本 Panel 的设计转译，照片只作参考。
- `wallpaper-pack`：按设备分别生成完整画布；连贯壁纸先建立原图锚点，再逐设备独立重构。

## 开始使用

```bash
git clone https://github.com/nevertoday/xxd-panel-114.git
mkdir -p ~/.codex/skills
ln -s "$(pwd)/xxd-panel-114" ~/.codex/skills/xxd-panel-114
```

也可以直接使用 `npx skills` 安装：

```bash
npx skills add https://github.com/nevertoday/xxd-panel-114 --skill xxd-panel-114
```

命令会从 GitHub 获取仓库并安装同名 Skill；需要用户级 Codex 安装时，可追加 `--global --agent codex --yes`。安装后重新启动 Agent 会话，然后调用 `$xxd-panel-114`。

<!-- xxd-readme-ads:start -->
## 关于 XXD

XXD 是小小东品牌名的缩写，本项目由小小东创建并维护： [@xiaoxiaodong01](https://x.com/xiaoxiaodong01).

## 广告信息｜XXD 付费服务与会员

> **广告与商业信息声明：** 以下二维码、会员与付费服务链接属于小小东的广告信息。是否扫码或购买完全自愿，不影响本开源项目的访问与使用。

### 小小东总控 · 将军总指挥 Skill · 100 元

一次支付 100 元获得本套将军总指挥 Skill（`xxd-panel-all`），用于主控、推荐、点将和批量调度全部士兵 Skills。扫码后请备注“将军总指挥 Skill”。

<!-- xxd-panel-command-system:start -->
**购买后可使用：主控全队的将军 Skill**

| 层级 | Skill | 负责什么 |
|---|---|---|
| **将军级** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | 识别当前可用的编号 Skills；按图片、主题和用途推荐；按编号点将；组织同图多风格试稿；为图片文件夹批量分配并逐项派发。 |
| **士兵级** | `xxd-panel-NNN` | 每个编号只执行自己独立的原始提示词与审美，把将军派发的单个任务完成为成品。 |

将军 Skill 是整个编号 Skills 队伍的总控入口。购买后即可使用，并获得安装、版本更新、队伍配置和调度方式的答疑。将军只负责组织与派发，不会改写、混合或覆盖士兵的原始美学；每张成品仍由被选中的士兵 Skill 独立完成。
<!-- xxd-panel-command-system:end -->

### 知识星球＋成员提示词库＋Skills 所有将军会员 · 699 元/年

[知识星球](https://wx.zsxq.com/group/15554814142882)、[小小东成员提示词库](https://vip.xiaoxiaodong.ai/)与 Skills 所有将军会员是同一份会员权益：**一次年费同时开通三项权益，无需重复付费。**

[Knowledge Planet](https://wx.zsxq.com/group/15554814142882) · [Member Prompt Library](https://vip.xiaoxiaodong.ai/)

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="XXD WeChat" width="280"></a></p>

---

<div align="center">

## ☕ 支持这个开源项目

如果项目对你有帮助，愿意的话，可以用小小东本人的微信或支付宝赞赏码支持算力。

<table><tr>
<td align="center"><a href="https://colors.xiaoxiaodong.ai/docs/images/wechat-reward-qr.png"><img src="https://colors.xiaoxiaodong.ai/docs/images/wechat-reward-qr.png" alt="XXD WeChat reward" width="180"></a><br><strong>WeChat</strong></td>
<td align="center"><a href="https://colors.xiaoxiaodong.ai/docs/images/alipay-reward-qr.png"><img src="https://colors.xiaoxiaodong.ai/docs/images/alipay-reward-qr.png" alt="XXD Alipay reward" width="180"></a><br><strong>Alipay</strong></td>
</tr></table>

</div>
<!-- xxd-readme-ads:end -->

## 许可证

本项目（包括 Skill、提示词、脚本、文档及随附样张）采用 **PolyForm Noncommercial License 1.0.0**。完整法律条文请见 [LICENSE](LICENSE)，官方页面见 <https://polyformproject.org/licenses/noncommercial/1.0.0>。

用人话说：

- 个人可以用于学习、研究、实验、测试、兴趣项目和私人娱乐；慈善机构、教育机构、公共研究/安全/卫生机构、环保组织及政府机构也可以使用。
- 在**非商业目的**下，你可以使用、复制、修改、制作衍生作品并分享；分享时必须同时提供本许可证（或上面的链接）以及作者提供的所有 `Required Notice:` 声明。
- 不允许用于商业产品或服务、收费交付、出售访问权或许可，或任何预期会带来商业应用的用途。需要商业使用时，请先向版权方另行取得书面许可。
- 本协议只授予其中明确写出的著作权许可和有限的专利许可，不授予商标、品牌名称或其他未明确授予的权利，也不能把你的许可再转授给他人。
- 如果收到书面违约通知，须在 32 天内纠正并采取实际补救措施，否则许可会立即终止；就专利侵权提出书面主张也会终止专利许可。
- 内容按“现状”提供，在法律允许的范围内不作任何担保，使用风险和可能的损失由使用者自行承担。
