# Documentary Director｜商业纪实短视频导演 Skill

面向商业纪实、创业人物访谈、企业探访和竖屏中长短视频的导演式策划 Skill。

它帮助创作者从目标观众出发，设计可兑现的开场、递进式提问、真实项目证据、声画关系、现场拍摄与独立复审。它不承诺爆款，也不以流量为由制造冲突或夸大商业事实。

## 安装

将 `documentary-director/` 整个文件夹放入 Codex/Agent 的 Skills 目录，确保 `SKILL.md` 位于该文件夹根目录。

Windows 常见路径：

```powershell
%USERPROFILE%\\.agents\\skills\\documentary-director
```

macOS / Linux 常见路径：

```bash
~/.agents/skills/documentary-director
```

如果从本仓库安装，可下载仓库 ZIP 后仅复制 `documentary-director/` 文件夹。

## 调用示例

```text
使用 $documentary-director，基于我提供的嘉宾资料，先做人物研究、目标观众与主叙事判断，再设计开场、递进式采访问题、声画方案和独立复审。先不要生成 PDF。
```

## 目录

- `SKILL.md`：工作流、边界、输出要求和硬性复审条件
- `references/methods.md`：方法来源及使用边界
- `references/review-template.md`：独立复审记录模板

## 事实与使用边界

- 嘉宾自述不自动等于独立核实事实。
- 未经确认的金额、营收、成本优势、客户名称、合作成果、团队规模与项目数量不得写成成片结论。
- 真实素材缺失时，必须说明并给出降级拍法，不得用无关画面冒充。
- 社区或品牌只能通过实际发生的合作与可验证价值呈现，不伪造第三方背书。
- 本 Skill 不承诺播放量、完播率或商业转化结果。

## 版本

0.1.0 · 初始公开版。尚未经过完整实拍与发布数据校准。
