# Codex-
第一次使用codex，完成其运行条件，并且简单用codex完成一个小任务

#初始界面

#点击加号，在GitHub上配置代码仓库

#首先需要在你的GitHub账号上面创建一个对应的仓库即可
点击“在 GitHub 上配置代码仓库”

因为当前仓库连一个 Git 提交都没有。为了让 Codex 有一个明确的基础版本，并能正常创建分支、对比修改和生成 PR，先放入一个 README.md 最稳妥。

第一步：给仓库创建第一个文件进入你的 GitHub 仓库：brucebe05/deeplearning，
在空仓库页面点击类似：creating a new file
或者：Add a README

文件名填写：README.md

内容写：# Deep Learning Practice这是一个用于学习 Python、PyTorch 和 Codex 的练习仓库。

然后点击：Commit changes，直接提交到 main 分支。

完成后回到你截图中的 Codex 页面，刷新一下，并确认仍然选择：
brucebe05/deeplearning
main

把下面这整段直接复制到截图上方的输入框中：

请在当前仓库中创建一个最小且可运行的 Python 计算器项目。

要求：

1. 创建 calculator.py
   - 实现 add(a, b)
   - 实现 subtract(a, b)
   - 实现 multiply(a, b)
   - 实现 divide(a, b)
   - 当除数为 0 时，divide 抛出 ValueError，并给出清楚的错误信息

2. 创建 main.py
   - 导入 calculator.py 中的函数
   - 分别演示加、减、乘、除
   - 运行 python main.py 时，在终端打印计算结果

3. 创建 test_calculator.py
   - 使用 Python 标准库 unittest
   - 测试加、减、乘、除
   - 测试除数为 0 的情况

4. 创建 .gitignore
   - 忽略 __pycache__
   - 忽略 .pytest_cache
   - 忽略 .venv

5. 更新 README.md
   - 说明项目文件结构
   - 说明如何运行 main.py
   - 说明如何运行测试

6. 不使用任何第三方 Python 库。

完成代码后，请执行：
python -m unittest -v

如果测试失败，请检查原因并修改，直到全部测试通过。

最后告诉我：
- 创建或修改了哪些文件
- 执行了什么测试
- 测试结果是否通过

点击输入框右下角的向上箭头，就会正式创建一个 Codex 任务。

## Codex 使用教程

[查看 Codex 与 GitHub 完整工作流程](docs/CODEX_WORKFLOW.md)
