# WE Learn 课程自动化

[English](README.md) | **简体中文**

在 **WE Learn**（外教社大学英语平台，`welearn.sflep.com`，主力课程《全新版大学英语 视听说教程》）上
自动完成练习与刷课。技能通过凭据库登录、打开课程任务（`SCO`）、用平台自己的界面作答、提交，并报告
完成状态。

它覆盖课件用到的五种题型，并记录了（附实测证据）为什么平台的「已完成 X/N」是**服务端数字**、普通前端
操作推不动它。

## 难点在哪

- **两套登录入口。** 公共站点会跳到 `sso.sflep.com`（统一认证，用户名=手机号/邮箱 + 密码）。密码
  由凭据库注入，agent 不接触明文。
- **跨子域 iframe。** 播放器把课件放在 `centercourseware.sflep.com` 的 `iframe#contentFrame` 里。
  父页面与 iframe 都设了 `document.domain = 'sflep.com'`，所以父页面能直接读写课件 DOM，无需折腾
  CDP 的 frame context。
- **AngularJS 课件。** 题目是自定义元素：`et-choice`（单选）、`et-tof`（判断）、`et-blank`（填空）、
  `et-multi-blank`（分类）。`et-choice` 的 id 后缀 `_N` 是题号，内部 `<li>` 是选项 A–D。
- **答案藏在 DOM 里。** 每个 `et-blank` 的隐藏 `.key` span 就是正确答案；每个 `et-multi-blank` 槽位也
  携带应填的词。读出来就能精确作答。
- **选词填空的浮层靠 `focus()` 打开，不是 `click()`。** 直接点 `span.blank` 不可靠；`span.blank.focus()`
  才会弹出 `div.optionsPicker`，再点词填入当前聚焦的空。
- **选项顺序可能每次打乱。** 重新作答必须按**文本**匹配，绝不能按位置——同一位置很容易对应到别的
  选项，直接 0 分。
- **SCORM API 是障眼法。** 课件从不调用页面的 `API_1484_11.SetValue/Commit`（挂 hook 看，日志一直是空的）。
  页面里的 `cmi.completion_status` 并不是驱动那个计数器的东西。
- **完成计数是服务端严格计数，比"答题"严。** 提交后能显示 `正确率：100%`，而「已完成 X/N」却不涨。
  实测中，完整 1× 实时播放整段音频（约 163 秒）+ 100% 作答 + 正常离开课程页，计数依旧不动。所以
  别承诺"全绿"；要如实告诉用户这个数字像是后端异步同步的。
- **直接导航到 `/student/course_info.aspx` 会跳回 SSO 登录页。** 这不是 session 坏了——用凭据库重新填，
  或从课程页点击链接 / 用 `StartSCO` 进入。
- **路由错位。** 只改 URL 里的 `sco` 参数，可能让 iframe 的 SPA 仍停留在上一个练习；这时"正确作答"
  会判到错误的页上。从课程页用 `StartSCO` 重开，并核对 iframe 面包屑。

## 依赖

- Hermes Agent，带 `browser_exec`（CDP）与 `browser_vault`（凭据库）。
- 一个已登录的 WE Learn 账号。技能从不猜测或手动输入密码。

## 安装

把仓库克隆进你的 skills 目录，例如：

```bash
git clone https://github.com/CakewthinSUm/welearn-course-automation.git \
  ~/.hermes/skills/media/welearn-course-automation
```

之后说一句「帮我做 Unit 2 的 Extended Listening」或「登录 WE Learn」即可触发。

## 目录结构

| 路径 | 用途 |
|---|---|
| `SKILL.md` | 前置声明 + 流程：登录、打开 SCO、按题型作答、完成计数的注意事项 |
| `references/site-notes.md` | 各组件的确切选择器与可复制 JS、SCORM hook、iframe 访问方式 |

## 实测行为

于 2026-12 在线上课件（`welearn.sflep.com`）实测；平台改版后选择器可能需要重新测试。

已在线上课件端到端验证：

- 通过 `sso.sflep.com` 的凭据库登录，以及 SSO 跳转后的重新登录。
- 用课程页的 `StartSCO` 和 `sessionStorage.lastscoid` 打开 SCO。
- 五种题型——单选、判断、选词填空、简答（textarea 与 contenteditable）、分类/多空——都答到
  `正确率：100%`。
- 读取隐藏的 `.key` 答案，以及「学习情况」里每个任务的用时。
- 确认课件不通过 SCORM 上报，且「已完成」计数不因答题或完整播放音频而上涨。

## 使用范围与伦理

仅用于你**自己的**账号。技能只操作平台正常界面（点击、输入、播放、提交），**不**伪造 SCORM `cmi`
值、学习记录或进度，也不会宣称平台尚未记录的完成。请自行遵守你所在课程与学校对自动化学习的规定。

## 许可

MIT © 2026 CakewthinSUm — 见 [LICENSE](LICENSE)。
