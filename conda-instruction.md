以下是 Conda 最常用的指令，按功能分类整理，方便查阅。

### 环境管理

|         操作          |                   指令                   |
| :-----------------: | :------------------------------------: |
| 创建环境（可指定 Python 版本） |   `conda create -n 环境名 python=3.10`    |
|        激活环境         |          `conda activate 环境名`          |
|       退出当前环境        |           `conda deactivate`           |
|       查看所有环境        | `conda env list` 或 `conda info --envs` |
|        克隆环境         |  `conda create --clone 旧环境名 -n 新环境名`   |
|       删除整个环境        |      `conda remove -n 环境名 --all`       |

### 包管理

|           操作           |                指令                 |
| :--------------------: | :-------------------------------: |
|       安装包（当前环境）        |        `conda install 包名`         |
|         安装指定版本         |     `conda install 包名=3.1.4`      |
| 从指定频道安装（如 conda-forge） | `conda install -c conda-forge 包名` |
|        查看已安装的包         |           `conda list`            |
|         更新指定包          |         `conda update 包名`         |
|         更新所有包          |       `conda update --all`        |
|          卸载包           |         `conda remove 包名`         |

### 环境导出与导入

|      操作       |                         指令                          |
| :-----------: | :-------------------------------------------------: |
| 导出环境（跨平台，仅包名） | `conda env export --from-history > environment.yml` |
| 导出环境（含精确版本号）  |        `conda env export > environment.yml`         |
| 从 yml 文件创建环境  |        `conda env create -f environment.yml`        |

### 实用工具与清理

|       操作       |                     指令                      |
| :------------: | :-----------------------------------------: |
| 查看 conda 版本与信息 |                `conda info`                 |
|    清理无用缓存与包    |             `conda clean --all`             |
|   查看某条命令的帮助    | `conda 命令 --help`（如 `conda install --help`） |

**小提示**：`-n` 是 `--name` 的简写，用于指定环境名称，例如 `conda install -n 环境名 包名` 可以直接向指定环境安装包，无需先激活 。