## 开发环境提示

本项目转为开发Astrbot插件而创建。

### Linux远程服务器

1. IP地址：`8.162.0.177`
2. 密码：`Dong.1024`
3. Astrbot服务位于docker容器内，使用docker exec -it astrbot /bin/bash进入
4. Astrbot配置文件路径：/AstrBot/data
5. Astrbot插件路径：/AstrBot/data/plugins
6. Astrbot插件数据文件路径：/AstrBot/data/plugin_data
7. Astrbot插件配置文件路径：/AstrBot/data/config

### 基础

1. 本项目资源存放在本地，最终会运行在linux服务器上。
2. 只可对远程服务器Astrbot容器中插件的代码进行修改
3. 不要添加任何报告文件，例如 xxx_SUMMARY.md。
4. 提交时，确保使用约定式提交信息，例如 `feat: add new agent for data analysis` 或 `fix: resolve bug in provider manager`。
5. 路径处理请使用 `pathlib.Path` 而不是字符串路径，并使用 `astrbot.core.utils.path_utils` 获取 AstrBot 数据和临时目录。
6. 设计 WebUI 对话框时，使用 `text-h3 pa-4 pb-0 pl-6` 作为对话框标题的基础类，对话框按钮使用 `variant="text"` 或 `variant="tonal"`。
13. 本项目python环境`"D:\Programs\git_repos\AstrBot\.venv\Scripts\python.exe"`

### KISS 与第一性原理

开发过程中遵循 KISS 原则并从第一性原理出发进行推理。在添加代码之前，先确定真正的问题、所需的行为以及最小的有用改动。不要堆砌功能、配置开关、抽象、依赖或兼容层，除非它们能直接解决当前问题并有明确的需求证据。

优先选择最简单、正确、可维护且与现有代码库一致的实现。如果某个更宏大的设计看起来很有吸引力，请将其缩减为当前所需的基本行为，把可选的扩展留到以后明确的需求中。


## PR 说明

1. 标题格式：使用约定式提交信息
2. 使用英文撰写 PR 标题和描述。

## commit说明

每次修改插件代码后，请自动在插件目录下执行以下操作：

1. `git add .`
2. `git commit -m "[类型] 简短描述改动"`
3. `git push`

类型用这些：feat（新功能）、fix（修复）、refactor（重构）、chore（杂项）
