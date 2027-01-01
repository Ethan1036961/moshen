# 墨审 · Moshen

在 VS Code 中审阅 Markdown 文档，支持修订留痕、批注回复、多人接续审阅和 AI 建议导入。一份 Markdown 文件即可完成审阅与交接。

Review Markdown in VS Code with tracked changes, threaded comments, and AI suggestion imports. Pass a single Markdown file between reviewers.

## 在 Markdown 里看清每个人改了什么

用不同颜色区分审阅人的改动。在审阅栏逐条接受或拒绝修订，也可以直接回复批注。

**See who changed what in Markdown**

Each reviewer has a color. Compare insertions, deletions and replacements in the text, then accept or reject changes and reply to comments in the review pane.

![深色界面中的夜读计划，三位审阅人的四处修订、两条批注及回复与正文并排显示。](images/01-track-changes.png)

## 开始审阅

1. 在 VS Code 桌面版打开本地 UTF-8 编码的 `.md`。在命令面板选择 **打开 Markdown 审阅**，或按 Mac **⌘⌥U**、Windows **Ctrl+Alt+U**。
2. 核对底部署名。首次使用时正文编辑关闭，选中文字后右键选 **添加批注**，就能提出意见。
3. 需要留痕时，打开 **编辑**，选择 **修订** 再输入。首次开启编辑默认选中 **直接编辑**，这种方式会同时修改底稿。
4. 打开 **审阅栏**，按正文顺序查看意见、回复批注，逐条或批量接受和拒绝修订。

墨审会自动保存到原文件。再次按快捷键可切换到原生源码，切换会结束本次墨审的撤销历史。源码编辑直接修改原文件，不生成修订。请保留审阅标记和文末记录，保存后再切回墨审。

## Get started

1. Open a local UTF-8 `.md` file in VS Code desktop. Run **Open Markdown Review** from the Command Palette or press **⌘⌥U** on Mac or **Ctrl+Alt+U** on Windows.
2. Check your reviewer name in the footer. Editing is off on first use. Select text, right-click and choose **Add Comment**.
3. To record changes, turn on **Edit** and choose **Track** before typing. **Direct** is selected the first time you enable editing and changes the accepted draft too.
4. Open the **Review pane** to reply, accept or reject changes individually or in batches.

Moshen saves to the same file automatically. Press the shortcut again for the native source editor. Switching ends the current Moshen undo history. Source edits change the file directly without tracking. Preserve review markers and end-of-file records, then save before switching back.

## 对照原句写批注

选中一句话，在旁边的小窗写下意见。需要看上下文时，可以拖开小窗，也可以在审阅栏里直接回复。

**Comment without losing your place**

Select a passage and add a comment beside it. Move the note to keep the text in view or reply directly in the review pane.

![活动邀请中选中了报名要求，批注小窗在原句上方，询问截止时间和报名链接。](images/02-inline-comment.png)

## 修订表格内容，给图和公式加批注

在 Markdown 表格中修订单元格内容，也可以针对整张 Mermaid 流程图或整条公式添加批注。

**Edit table cells and comment on diagrams and equations**

Track edits inside Markdown table cells. Attach a comment to an entire Mermaid diagram or equation.

![夜读席位分配表的一处单元格修订、预约流程图和 80% 的预约占比公式同屏显示，右侧是整图及公式批注。](images/03-tables-diagrams-math.png)

## 交接审阅原稿，导出干净副本

把带有修订和批注的原文件交给下一位审阅人。需要干净副本时，可以导出含待审改动的工作稿，或仅含已确认内容的底稿。

**Share a review or export a clean copy**

Pass the original .md file to the next reviewer with changes and comments intact. Export a clean working draft with pending changes or an accepted draft without them.

![英文界面的更多操作菜单显示导出当前工作稿、导出已确认底稿及保存审阅副本。](images/04-export-markdown.png)

## 要发哪一份？

| 交给谁 | 选择 | 对方会看到什么 |
| --- | --- | --- |
| 下一位审阅人 | 保存后的原文件 | 全部审阅记录，包括删文、署名、批注和回复 |
| 想先看修改效果的人 | 导出当前工作稿 .md | 包含待审改动的正文，无审阅标记 |
| 只接收定稿的人 | 导出已确认底稿 .md | 排除待审改动的正文，无审阅标记 |

**“最终状态”只改变显示。** 发送前请打开导出的副本核对内容。接续审阅请使用兼容版本的墨审，按顺序传递文件。文中引用的本地图片需要另附，并保留相对路径。

## 导入 AI 建议

保存原稿，在 **… → 网页版 AI 审阅** 中导出审阅稿或复制提示词。你决定是否将材料交给 AI。在同一份原稿中选 **导入 AI 审阅建议**，选择或粘贴返回的 JSON，核对建议后再导入。新增修订仍需审阅。

## 隐私、许可与反馈

墨审在本地处理文稿与审阅记录，不主动上传文稿，不内置行为追踪。默认署名可能取自系统账户。向第三方分享材料前请核对保密要求。

个人和企业均可免费使用本版本，包括商业用途。墨审自有部分采用专有许可。随附文件 `LICENSE.txt`、`PRIVACY.md` 和 `THIRD-PARTY-NOTICES.txt` 分别列出使用许可、隐私说明及第三方声明。

在 Marketplace 的 **Q&A** 提问时，请附上系统、VS Code 和墨审版本以及复现步骤。问答公开，请使用虚构示例。

---

## Which file should I send?

| Recipient | File | Contents |
| --- | --- | --- |
| Next reviewer | Saved original | Review history, including deleted text, names, comments and replies |
| Reader evaluating proposals | Export working draft (.md) | Pending changes included, review markup removed |
| Reader receiving approved text | Export accepted draft (.md) | Pending changes excluded, review markup removed |

**The Final view only changes what is displayed.** Check the exported copy before sending it. Pass the original between reviewers in turn using compatible versions of Moshen. Send referenced local images separately and keep their relative paths.

## Import AI suggestions

Save your file. Under **… → Web AI review**, export a review copy or copy a prompt. You decide whether to share material with an AI service. In the same original file, choose **Import AI suggestions**. Select or paste the returned JSON and check the suggestions before importing. New changes remain pending.

## Privacy, license and feedback

Moshen processes reviews locally, does not upload documents and includes no behavioral tracking. Your default reviewer name may come from your system account. Check confidentiality before sharing.

This version is free for personal and business use, including commercial work. Moshen’s own code is proprietary. See the bundled `LICENSE.txt`, `PRIVACY.md` and `THIRD-PARTY-NOTICES.txt`.

For help, include your OS, VS Code and Moshen versions and steps to reproduce in Marketplace **Q&A**. Questions are public. Use fictional examples.
