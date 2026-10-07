# AstrBot 插件开发指南与规范 (AGENTS.md)

## 项目定位与结构

本项目专为开发与维护 AstrBot 第三方插件而设立。
各个插件以独立 Git 仓库（Submodule/子项目）的形式收敛于本项目根目录下进行统一管理与开发（例如 `astrbot_plugin_token_tracker`、`astrbot_plugin_opencode`、`astrbot_plugin_astrbot_enhance_mode`）。

- **工作流**：本地编写代码、格式化与测试 -> 提交推送至对应插件的 GitHub 仓库 -> 在 Linux 远程服务器上的 AstrBot 运行环境中加载并验证。

---

## 本地开发环境

1. **Python 解释器路径**：
   - 本工作区虚拟环境：`D:\Programs\astrbot plugins\.venv\python.exe`

---

## Linux 远程服务器与 Docker 环境

1. **服务器连接信息**：
   - IP 地址：`8.162.0.177`
   - SSH 用户名：`root`
   - SSH 密码：`Dong.1024`
2. **Docker 容器操作**：
   - 容器名称：`astrbot`
   - 进入容器：`docker exec -it astrbot /bin/bash`
   - 重启容器：`docker restart astrbot`
   - 查看实时日志：`docker logs -f --tail 100 astrbot`
3. **目录映射关系**：
   - AstrBot 数据根目录：宿主机 `/root/Bot/AstrBot/data` ↔ 容器内 `/AstrBot/data`
   - AstrBot 配置文件根目录：宿主机 `/root/Bot/AstrBot/data/cmd_config.json` ↔ 容器内 `/AstrBot/data/cmd_config.json`
   - 插件路径：宿主机 `/root/Bot/AstrBot/data/plugins` ↔ 容器内 `/AstrBot/data/plugins`
   - 插件持久化数据路径：宿主机 `/root/Bot/AstrBot/data/plugin_data` ↔ 容器内 `/AstrBot/data/plugin_data`
   - 插件配置文件路径：宿主机 `/root/Bot/AstrBot/data/config` ↔ 容器内 `/AstrBot/data/config`

---

## 插件开发基础规范

1. **修改范围限制**：只可对插件目录下的代码进行修改，严禁修改 AstrBot 本体核心代码，亦不可在远程服务器修改无关系统配置。
2. **禁止添加报告文件**：严禁在项目中添加任何过程性或总结性报告文件（例如 `xxx_SUMMARY.md`、`REPORT.md` 等）。
3. **日志**：日志使用 `from astrbot.api import logger`。
4. **路径处理规范**：
   - 严禁使用字符串拼接路径，必须使用 `pathlib.Path`。
   - 获取 AstrBot 数据根目录必须使用 `astrbot.core.utils.path_utils.get_astrbot_data_path()`（或 `astrbot.core.utils.astrbot_path`）。
   - 插件产生的所有持久化数据（如 SQLite 数据库、缓存文件、下载资源等），必须存放在 `plugin_data/<插件名>/` 目录下，严禁直接写入插件源码目录。
5. **跨平台与资源释放**：
   - 必须兼顾 Windows（本地开发）与 Linux（远程 Docker 容器）的跨平台兼容性。
   - 在处理 SQLite 连接或文件 I/O 时，必须确保在任务结束或清理流程中显式关闭连接与释放文件句柄，避免 Windows 下出现文件锁定（WinError 32）错误。
6. **WebUI 页面与对话框设计**：
   - 设计 WebUI 对话框时，标题使用 `text-h3 pa-4 pb-0 pl-6` 作为基础类。
   - 对话框按钮使用 `variant="text"` 或 `variant="tonal"`。
   - 修改 WebUI 时保持组件化和整洁，避免重复代码。
7. **插件生命周期**：
   - 正确实现 `async def terminate(self)` 方法，在插件卸载或重载时优雅注销拦截器、关闭持久化连接或取消后台任务。
8. **产出展示**：
   - 每次修改完成后都必须向用户展示产出了哪些东西。
9. **插件版本号更新**：
   - 每次修改完成后，更新 `metadata.yaml` 文件中的 `version`字段。

---

## KISS 与第一性原理

开发过程中遵循 KISS 原则并从第一性原理出发进行推理。在添加代码之前，先确定真正的问题、所需的行为以及最小的有用改动。不要堆砌功能、配置开关、抽象、依赖或兼容层，除非它们能直接解决当前问题并有明确的需求证据。

优先选择最简单、正确、可维护且与现有代码库一致的实现。如果某个更宏大的设计看起来很有吸引力，请将其缩减为当前所需的基本行为，把可选的扩展留到以后明确的需求中。

### 避免不必要的辅助函数

优先内联实现而非抽象。避免过度工程化，除非绝对必要，不要创建辅助函数：

1. **内联优先**：如果一段逻辑可以在主函数中直接实现而不破坏整体可读性，**不要**将其提取为新的辅助函数。
2. **辅助函数的严格理由**：只有当满足以下至少一个条件时，才可以创建单独的辅助函数：
   - **高度复用**：完全相同的逻辑在 **3 个或更多** 不同位置重复出现。
   - **极端复杂**：内联该逻辑会使主函数过长（例如超过 50 行）或严重偏离主执行流程。
3. **不要碎片化**：不要为了形式上的“整洁代码”而将连续的线性逻辑（例如单个 API 调用、简单的表单验证或一次性数据格式化）拆分成小函数。
4. **保持上下文紧凑**：在主函数块内直接处理边界情况、错误捕获和日志记录，而不是将它们外包出去。
5. **重构约束**：修改现有代码时，不要改变当前的函数结构或提取代码到新的辅助函数中，除非现有代码已经违反了上述复杂性或复用规则。

### Google 风格文档字符串规范

- **为复杂内容添加注释**：为任何不明显的函数、方法或复杂业务逻辑添加清晰的注释。
- **Google 格式**：所有文档字符串必须严格使用 Google 格式（`Args:`、`Returns:`、`Raises:`）。

示例：
```python
def calculate_metrics(user_id: int, force_refresh: bool = False) -> dict:
    """计算用户的指标数据。

    Args:
        user_id: 用户的唯一标识符。
        force_refresh: 是否强制刷新缓存数据。

    Returns:
        包含指标统计信息的字典。

    Raises:
        ValueError: 当 user_id 无效时引发此错误。
    """
    # 此处为内联实现...
```

---

## Git 提交与 PR 规范

### 插件修改后自动 Commit & Push

每次修改某个插件的代码后，请自动在**对应插件目录下**执行以下操作：

1. `git add .`
2. `git commit -m "[类型] 简短描述改动"`
3. `git push`

**Commit 类型说明**：
- `feat`: 新增功能
- `fix`: 修复缺陷
- `refactor`: 代码重构（不改变现有行为）
- `chore`: 杂项改动（工程配置、依赖更新等）
- `docs`: 文档变动
- `test`: 单元测试补充与修正

示例：
- `git commit -m "feat: add support for EmbeddingProvider token tracking"`
- `git commit -m "fix: resolve today_cached_tokens missing in get_overview"`

### PR 说明

1. **标题格式**：使用约定式提交格式（Conventional Commits），例如 `feat: ...` 或 `fix: ...`。
2. **语言要求**：使用英文撰写 PR 标题和描述。
