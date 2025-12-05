# Scripts 个人脚本集合

这是一个包含常用的自动化脚本的仓库，用于提高开发效率。

## 脚本列表

### 1. `newpath` - PATH 管理工具

一个便捷的 bash 脚本，用于将目录添加到 shell 的 PATH 环境变量中（写入 `~/.zshrc`），自动避免重复添加。

**特点：**

-   自动规范化目录路径
-   防重复添加机制
-   修改后提示如何生效

**用法：**

```bash
./newpath <目录路径>
```

**示例：**

```bash
./newpath ~/bin
./newpath ~/.local/scripts
```

**效果：**

-   首次执行会将路径添加到 `~/.zshrc`，并提示运行 `source ~/.zshrc` 使其立即生效
-   重复执行不会产生重复条目

---

### 2. `newpy` - Python 项目生成器

一个功能强大的 bash 脚本，用于快速创建包含虚拟环境的 Python 练习项目。

**特点：**

-   快速生成 Python 项目结构
-   自动创建和配置虚拟环境
-   支持选择 Python 版本
-   可选的 Git 初始化
-   跨平台兼容性（macOS Bash 3.2+ 支持）
-   国际化支持（UTF-8）

**用法：**

```bash
./newpy [OPTIONS] <项目名>
./newpy [OPTIONS] <路径> <项目名>
./newpy --help
```

**OPTIONS：**

-   `--git true|false|1|0` 或 `-g true|false|1|0`：是否初始化 Git（默认：false）

**示例：**

```bash
./newpy my_project                    # 在当前目录创建项目
./newpy ~/projects my_project         # 在指定目录创建项目
./newpy --git true my_project         # 创建项目并初始化 Git
./newpy -g 1 ~/projects my_project    # 指定路径并初始化 Git
```

**工作流程：**

1. 检查项目目录是否存在或为空
2. 显示可用的 Python 版本列表（交互模式）
3. 选择 Python 版本创建虚拟环境
4. 可选：初始化 Git 仓库
5. 项目创建完成

---

## 安装

### 方法一：添加到 PATH

将脚本目录添加到 PATH，即可在任何地方直接调用脚本名：

```bash
./newpath /path/to/this/scripts
source ~/.zshrc
```

之后就可以直接使用：

```bash
newpath ~/bin
newpy my_project
```

### 方法二：创建符号链接

```bash
ln -s /path/to/this/scripts/newpath /usr/local/bin/
ln -s /path/to/this/scripts/newpy /usr/local/bin/
```

### 方法三：直接执行

```bash
/path/to/this/scripts/newpath ~/bin
/path/to/this/scripts/newpy my_project
```

---

## 依赖

-   **newpath**：bash、标准 Unix 工具（grep、find 等）
-   **newpy**：bash、python3、pip、（可选）git

---

## 注意事项

-   所有脚本都需要执行权限：`chmod +x scriptname`
-   `newpy` 可能会提示输入 sudo 密码（取决于虚拟环境的安装位置）
-   建议在运行脚本前检查脚本内容，确保其安全性

---

## 许可证

个人使用
