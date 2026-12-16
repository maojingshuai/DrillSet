# WorkBuddy 工作流约定（DrillSet）

项目路径：`D:\Study\workspace\Git\DrillSet`

- 只在 `my-custom` 分支开发，不直接在 `main` 上改代码。
- 提交后只推送到 `origin my-custom`（`origin` = https://github.com/maojingshuai/DrillSet.git）。
- 禁止推送到 `upstream`；`upstream` 仅用于拉取原作者更新，合并用 fetch/merge，不要 rebase 已推送分支。
- 禁止提交 `.venv/`、`__pycache__/`、`*.pyc`、密钥、token、个人题库等敏感或大文件。
- Python 统一使用 `.venv/Scripts/python.exe`，不要用全局 Python 安装依赖；安装依赖用 `.venv/Scripts/python.exe -m pip install -r requirements.txt`。
- 终端统一使用 Git Bash，编辑器使用 VS Code。
- 修改代码前先运行 `git status`，修改后用 `.venv/Scripts/python.exe quiz_app.py` 或语法检查验证。
- 涉及删除、重置、强推、覆盖远程历史等危险操作前必须先确认。
