# ToDo deadline list · 本地分享版

[中文](#中文) | [English](#english)

<a id="中文"></a>

## 下载后直接用

[下载 ZIP](https://github.com/floatingbb/todo-ddl/archive/refs/heads/main.zip) → 全部解压 → 用 Chrome 或 Edge 打开根目录的 **`ToDo.html`**。无需安装 EXE、Node.js 或配置密钥。

打开「管理课程」替换示例课程，再点「添加任务」。数据留在本机浏览器，换设备或移动文件前先导出 JSON。

一个使用柔和配色的课程待办工作台。页面、样式和脚本全部包含在 `ToDo.html` 中，下载后直接用浏览器打开，无需安装依赖、构建项目、注册账号或配置服务器。

> **这是本机保存的单文件程序，不支持账号登录或多设备自动同步。** 电脑、手机、不同浏览器之间的数据各自独立；相同 GitHub 账号、浏览器账号或同一个 HTML 文件，都不会让本程序自动同步任务。跨设备迁移需手动导出、导入 JSON。

## 移动端与功能更新

点击「快速添加 · 本周截止」识别常见中文日期、时间与已建课程，核对后保存。可一次创建最多 16 周的重复任务，查看七天截止分布，归档课程或恢复最近 8 次本机修改前的快照。课程、任务和设置整包保存，保留旧版读取能力。导入时拦截重复编号，存储失败时提示手动导出。通过「导出课程任务」交给每日事件，再导入其完成状态文件。

## 性能优化

标签页隐藏时暂停每分钟的任务列表和时间轴重绘，切回时立即更新截止时间。


## 快速开始

1. 在“管理课程”中修改两个示例课程，或添加自己的课程。
2. 点击“添加任务”，设置名称、所属课程、重要性、截止日期时间和说明。
3. 在“工作台设置”中修改标题、说明和主题颜色。

首次打开只有“示例课程 A / 示例课程 B”，没有预置任务。下载后的文件可以离线使用，无外部脚本、字体服务、登录服务或数据接口依赖。浏览器需允许 JavaScript、`localStorage`，并支持页面使用的现代 CSS。

## 最新更新

- **已完成任务折叠**：电脑、手机都将完成任务集中到“已完成 N 项”，默认收起，点击展开后仍可编辑、删除或改回未完成。
- **展开状态保留**：当前视图每分钟刷新时间提示时不会突然收起；切换到“已完成”筛选默认展开，也可以手动收起。
- **手机双行筛选**：课程标签位于状态标签正上方，两行左右对齐，课程较多时可横向滑动；电脑课程分类继续放在侧栏。
- **紧凑手机界面**：四个紧凑统计卡、可折叠课程进度、固定在右下角的添加任务按钮和底部弹窗。
- **本地 JSON 备份**：电脑顶部、手机“⋯”菜单提供导出/导入入口，支持手动迁移数据。
- **交互修复**：全部任务按钮不再重复绑定事件；主题预览取消、点叉、点遮罩或按 Esc 都会恢复原色，点保存才持久保存。

## 完整功能

| 功能 | 行为 |
| --- | --- |
| 课程分类 | 添加、修改名称和颜色、上下调整顺序、按课程筛选。 |
| 删除课程 | 有关联任务时阻止删除，需先修改任务所属课程或删除任务；删除前确认。 |
| 新建与编辑任务 | 支持名称、所属课程、说明、高/中/低重要性及可选截止日期和时间。 |
| 截止时间 | 时间默认 23:59，可修改；也可不设置截止日期。 |
| 状态切换 | 未开始、进行中、已完成；可使用下拉框或复选框，记录完成时间。改回未完成后退出完成分组。 |
| 删除任务 | 删除前确认，没有回收站或撤销。 |
| 组合筛选 | 课程与状态组合筛选，可重置。 |
| 排序 | 未完成任务按截止时间从早到晚，无截止日期的靠后；完成任务在折叠区按完成时间由近到远排列。重要性以标签展示，不决定排序。 |
| 已完成折叠 | 默认收起，显示数量；展开后全部操作仍可用。当前视图刷新保留展开状态，重新打开页面会重新初始化，不跨设备同步。 |
| 总体统计 | 全部课程的任务总量、已完成量、进行中数量、整体完成率及进度条，不随局部筛选改为局部统计。 |
| 课程进度 | 按课程显示已完成任务比例，可展开/折叠进度区域。 |
| DDL 时间线 | 按截止时间显示有截止日期的未完成任务，展示剩余时间或逾期时长。完成任务自动移除。 |
| 可视化时间轴 | 区分逾期与未来任务，按时间比例分布未来任务，并有文字列表补充。 |
| 自动刷新时间 | 页面打开时每分钟刷新倒计时和逾期时间，依赖设备当前时间与本地时区。 |
| 完成反馈 | 新完成任务时显示庆祝动画。 |
| 自定义工作台 | 修改标题、说明、主题主色、辅助色、背景色；颜色支持预览，保存才提交。 |
| 手机适配 | 精简顶部、本地备份菜单、双行筛选、紧凑卡片、固定添加按钮、底部弹窗。 |
| 弹窗 | 关闭按钮、点击遮罩和 Esc 关闭。 |
| 本机保存 | 课程、任务、设置写入当前浏览器的 `localStorage`；不会写回 HTML 文件。 |
| JSON 备份 | 导出课程、任务、完成时间及设置；导入按记录编号合并。 |

## 使用备份和跨设备迁移

### 导出

电脑点击顶部“导出备份”；手机点“⋯”再点“导出备份”。保存下载的 `StudyBloom-local-日期.json`。导出不删除原记录。

### 导入

在目标设备打开程序，电脑顶部或手机“⋯”菜单点“导入备份”，选择 JSON 并确认。

- 导入是**合并**，不是整库替换；相同 `id` 的记录以导入文件为准。
- 未出现在备份中的现有记录不会自动删除。
- 名称相同但编号不同的记录不会自动去重。
- 工作台名称和主题设置也会随备份导入。
- 选择本程序或兼容版本导出的 JSON，文件需在 5 MB 以内；格式、编号或颜色字段不合法时会拒绝导入。
- JSON 含个人任务和说明，请自行妥善保存，勿上传到公开仓库。

手动导出/导入只是迁移或备份，**不是实时同步**。两台设备继续各自编辑后，记录不会自动合并。

## 更新程序时保留已有数据

本次更新保留分享版原有的三个存储键，不自动读取、迁移、覆盖或清空其他版本的键：

```text
studybloom_public_local_courses_v1
studybloom_public_local_tasks_v1
studybloom_public_local_settings_v1
```

更新前先导出一份 JSON。用新代码覆盖原文件时，尽量保留原路径、原文件名、同一浏览器及同一浏览器用户配置。直接打开下载目录中的另一份文件可能读不到原记录；可通过导入 JSON 恢复到该副本。

独立键用于防止版本误用，并非安全隔离或加密。多份使用相同键的页面，如果处在同一个浏览器存储范围内，仍可能共用或互相覆盖数据。

## 数据保存的限制

- **没有账号、服务器、云数据库或自动多设备同步。** GitHub 只分享代码，不保存你填入的任务。
- 复制 HTML 只会复制程序，不会复制浏览器里的记录。备份 HTML 不能代替备份 JSON。
- 不同设备、浏览器、用户配置的数据通常各自独立。
- 通过 `file://` 打开时，存储行为取决于浏览器；移动、改名或更换打开方式后可能无法访问原数据。
- 清理浏览器站点数据、删除用户配置、隐私模式退出或存储受限，都可能导致数据丢失或保存失败。
- 没有跨标签页合并机制；同一存储位置同时打开多个页面编辑可能互相覆盖，建议只在一个页面编辑。
- 关闭页面后不会在后台运行，没有系统推送、邮件、短信或日历提醒。
- 截止时间按设备本地时区解释，日期展示不包含年份；跨时区使用需核对时间。
- 本机数据没有加密或独立密码保护。共用浏览器配置的人可能访问记录。
- 手机能否直接打开本地 HTML 取决于系统、浏览器和打开方式；文件预览器未必执行脚本或允许持久存储。

## 隐私与网络

- 公开文件只含程序、通用示例课程和说明，不包含作者的任务、完成记录、截图、浏览器缓存、个人备份或账号配置。
- 源码没有数据上传、网络同步、埋点或外部脚本/字体依赖。
- SVG 图标中的命名空间地址用来描述 SVG，不是同步接口。
- 后续自行部署到静态托管服务时，服务商可能记录访问请求；这不代表任务会同步。
- 请勿将个人数据硬编码到程序、截图、issue 或提交历史里。

## 文件结构与技术

```text
ToDo.html    完整单文件程序，内嵌页面、样式、交互和本地备份工具
README.md    功能、使用方法、数据与隐私限制
.gitignore   仅允许已检查的发布文件，减少误提交本机数据
```

使用原生 HTML / CSS / JavaScript 和浏览器 `localStorage`。不需要安装包管理器、运行构建命令或配置 API Key。修改文件后直接重新打开即可。

---

## English

Extract the [ZIP](https://github.com/floatingbb/todo-ddl/archive/refs/heads/main.zip) and open `ToDo.html` in a desktop browser. Back up your tasks as JSON before moving the file.

### ToDo Deadline List

A course-based task dashboard with soft colors, deadline tracking, and progress summaries. The entire application is contained in **`ToDo.html`**: download it and open it in a modern browser, with no dependency installation, build step, registration, or server.

**This is a local-only application. It has no account login or automatic synchronization between devices or browsers.**

### Features

- Add, rename, color, reorder, and filter courses.
- Create and edit tasks with a course, description, high/medium/low importance, and optional deadline. The default deadline time is 23:59.
- Track not-started, in-progress, and completed states, with completion timestamps and a collapsible completed section.
- Combine course and status filters.
- View overall completion statistics, course progress, and a deadline timeline with remaining or overdue time.
- Customize the dashboard title, description, and theme colors; previews are saved only after confirmation.
- Use a compact mobile layout, touch-friendly dialogs, and JSON backup/import.

Incomplete tasks are sorted by deadline, with undated tasks last. Completed tasks are sorted by completion time, newest first. Importance is displayed as a label and does not determine sorting. Time indicators refresh every minute while the page is open.

### Quick start

1. Choose **Code → Download ZIP** and extract the repository.
2. Open `ToDo.html` in a browser; GitHub's source viewer does not run the app.
3. Use “管理课程” (Manage courses) to replace the two example courses.
4. Use “添加任务” (Add task) to enter your tasks.
5. Open “工作台设置” (Dashboard settings) to adjust the title and colors.

The initial file contains two generic example courses and no tasks. It can run offline without external scripts, fonts, login services, or data APIs. JavaScript and `localStorage` must be available. Mobile file previewers may not execute the application or allow persistent storage.

### Backups and migration

Use “导出备份” (Export backup), or the mobile “…” menu, to download JSON containing courses, tasks, completion times, and settings. Import the backup on the target device.

Import **merges** records: matching IDs use imported values, existing records absent from the backup remain, and identically named records with different IDs are not automatically deduplicated. Supported backups must be within 5 MB and pass format validation.

### Storage and limitations

- Records are stored in the current browser's `localStorage`, not written back into the HTML file.
- Copying the HTML copies the program, not your records. The HTML is not a data backup.
- Clearing browser data, using private browsing, renaming or moving a local file, or switching browser profiles may make records unavailable.
- Manual JSON transfer is not live sync. Simultaneously editing multiple tabs may overwrite changes.
- Deletion requires confirmation but has no recycle bin or undo. Courses with linked tasks cannot be deleted until those tasks are reassigned or removed.
- There are no background reminders, system push notifications, emails, SMS, or calendar alerts after closing the page.
- Deadlines use the device's local time zone; check them when traveling.
- Local records are not encrypted or protected by an independent password.

Before replacing the application file, export JSON and retain the same path, filename, browser, and profile where possible. Keep personal backups private.

### Technology and privacy

Built with plain HTML, CSS, JavaScript, and browser local storage. The shared source contains generic examples rather than the author's tasks or backups. It has no data-upload, analytics, cloud-sync, external-script, or external-font dependency. See the Chinese guide above for the full behavior table and storage-key details.
