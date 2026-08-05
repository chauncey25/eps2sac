# EPS2SAC

EPS2SAC 是一个面向地震台阵数据整理的 Jupyter Notebook 工具。它会递归扫描总输入目录中的所有台站，读取 EPS/MiniSEED 连续波形，按台站并行处理，并将数据切分为按 UTC 自然日保存的 Z、N、E 三分量 SAC 文件。用户只需指定输入目录、输出目录和并行进程数，其余台站发现、通道识别、缺口补零、SAC 头段写入、进度显示、断点续跑和结果检查均由程序自动完成。

适合以下场景：

- 一个总目录下包含数十至上百个台站文件夹；
- 原始 EPS/MiniSEED 连续数据需要统一转换为逐日 SAC；
- 需要保留台站坐标、通道、采样率和时间等关键元数据；
- 希望利用多核 CPU 并行转换，并获得可追踪的 CSV 处理清单。

## 1. 功能

`eps2sac.ipynb` 用于批量读取一个总目录下的 EPS/MiniSEED 台站数据，按台站多进程并行处理，并按 UTC 自然日输出 Z、N、E 三个单分量 SAC 文件。

用户只需要设置：

```python
EPS_INPUT_ROOT = r"D:\EPS_DATA"
SAC_OUTPUT_ROOT = r"D:\EPS2SAC_OUTPUT"
N_STATION_WORKERS = 3
```

程序会自动完成台站发现、同名目录去重、EPS 解压、跨日切分、Z/N/E 合并、缺口补零、SAC 头段写入、断点续跑、warning 分类和最终完整性检查。

## 2. 交付文件

```text
eps2sac/
├─ eps2sac.ipynb
├─ README.md
├─ environment.yml
├─ requirements.txt
└─ .gitignore
```

给其他用户时，应提供以上五个文件。

## 3. 输入目录要求

总目录下可以包含任意层级和任意数量的台站文件夹。每个台站文件夹必须包含 `DATAFILE.LST`；EPS 数据文件名由该清单提供，可选 `.LOG` 文件用于提取台站经纬度和高程。

```text
EPS_INPUT_ROOT/
├─ station_A/
│  ├─ DATAFILE.LST
│  ├─ *.LOG
│  └─ EPS/MiniSEED 数据文件
├─ station_B/
│  ├─ DATAFILE.LST
│  └─ ...
└─ station_C/
   └─ ...
```

包含 `DATAFILE.LST` 的文件夹名称会作为输出台站名。同名台站目录只处理按路径排序后的第一份，其余副本会提示并跳过，因此不同台站文件夹应使用唯一名称。

支持的通道尾码为：

| 原始通道尾码 | 输出分量 |
|---|---|
| `Z` | Z |
| `N` 或 `1` | N |
| `E` 或 `2` | E |
| `3` | Z |

同一天缺少整个 Z、N 或 E 分量时，该台站日不会输出。分量存在但数据全为零时仍会输出，并可通过清单中的 `nonzero_fraction=0` 识别。

## 4. 推荐安装：Conda YAML

本项目是独立 notebook，不是 Python 库，因此推荐使用 `environment.yml`。YAML 可以一次安装 Python、ObsPy、Jupyter 内核和全部科学计算依赖。`pyproject.toml` 主要用于可安装 Python 包，当前场景不需要。

先安装 Miniconda、Anaconda 或 Miniforge，然后在项目目录运行：

```powershell
conda env create -f environment.yml
conda activate eps2sac
python -m ipykernel install --user --name eps2sac --display-name "Python (eps2sac)"
```

更新已经创建的环境：

```powershell
conda env update -n eps2sac -f environment.yml --prune
```

在 VSCode 中还需要安装 Microsoft 的 **Python** 和 **Jupyter** 扩展。打开 notebook 后，在右上角选择 `Python (eps2sac)`。

也可以启动 JupyterLab：

```powershell
conda activate eps2sac
jupyter lab
```

## 5. Pip 备用安装

无法使用 Conda 时，可以使用 `requirements.txt`：

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name eps2sac --display-name "Python (eps2sac)"
```

Windows 上 ObsPy 及其底层依赖使用 Conda 通常更稳定，因此 Conda YAML 仍是首选。

## 6. 直接和间接依赖

程序直接使用的第三方包：

| 包 | 用途 | 已验证版本 |
|---|---|---|
| Python | 运行环境 | 3.11.15 |
| NumPy | 波形数组、补零和统计 | 1.26.4 |
| pandas | CSV 清单与质量控制 | 2.2.3 |
| ObsPy | MiniSEED/EPS 读取和 SAC 写入 | 1.5.0 |
| Joblib/Loky | Windows 下台站级多进程并行 | 1.5.3 |
| IPython/ipykernel | VSCode/Jupyter 内核 | IPython 9.15.0、ipykernel 7.3.0 |
| nbformat | notebook 格式支持 | 5.10.4 |
| JupyterLab | 可选的 notebook 界面 | 4.x |

Python 标准库还使用 `pathlib`、`json`、`os`、`re`、`sys`、`time`、`warnings` 和 `collections` 等；它们不需要单独安装。

ObsPy 会自动安装 SciPy、Matplotlib、lxml、SQLAlchemy 等自身依赖，用户无需逐个列出或手动安装。

## 7. 运行方法

1. 选择 `Python (eps2sac)` 内核。
2. 执行第一个代码单元，设置输入总目录、输出目录和并行数。
3. 执行最后一个代码单元。
4. 等待 `最终检查: PASS`。

首次转换会显示每个台站的开始信息，并每完成 5 天显示一次进度：

```text
[station_A] 开始转换：29 个 EPS 文件
[station_A] 进度：已完成 5 天，最新 2025.169
[station_A] 进度：已完成 10 天，最新 2025.174
[station_A] 转换完成：共 35 个三分量日
```

并行数建议：

- 8 GB 内存：`1`
- 16 GB 内存：`2`
- 32 GB 及以上：从 `3` 开始测试

并行数大于台站数不会增加速度。磁盘吞吐量成为瓶颈后，继续增加进程也不会更快。

## 8. 输出结构

```text
SAC_OUTPUT_ROOT/
├─ station_A/
│  ├─ 2025.165/
│  │  ├─ station_A_2025_165.Z.sac
│  │  ├─ station_A_2025_165.N.sac
│  │  └─ station_A_2025_165.E.sac
│  ├─ daily_sac_manifest.csv
│  ├─ daily_sac_errors.csv
│  ├─ eps_read_warnings.csv
│  └─ conversion_state.json
├─ daily_sac_manifest_all_stations.csv
├─ daily_sac_errors_all_stations.csv
├─ daily_zne_qc.csv
├─ eps_read_warnings_all_stations.csv
├─ eps_read_warning_summary.csv
└─ final_integrity_check.csv
```

建议每套输入数据使用独立的输出目录。最终检查会把不属于本次清单的旧 SAC 标记为错误，防止历史文件混入新结果。

## 9. 日文件处理规则

- 使用 UTC 自然日，起点为 `00:00:00.000`。
- 每个分量输出固定 24 小时。
- 日首尾和日内缺口补 `0`。
- 输出数据转换为 `float32`，避免整数 MiniSEED 补浮点零时报类型错误。
- 不进行去仪器响应、滤波、去趋势、归一化或白化。
- SAC 为单道格式，Z/N/E 分别写入三个文件；`.zne` 只作为 CSV 中的三分量组标识。

## 10. SAC 头段

写入或由 ObsPy自动生成的主要字段：

| 字段 | 内容 |
|---|---|
| `knetwk` | 原始台网代码 |
| `kstnm` | 台站文件夹名，SAC 中最多 8 个字符 |
| `kcmpnm` | `BHZ`、`BHN`、`BHE` |
| `nzyear`—`nzmsec` | UTC 日起始时间 |
| `delta`、`npts`、`b`、`e` | 采样间隔、点数和时间范围 |
| `stla`、`stlo`、`stel` | 从 `.LOG` 提取的坐标和高程 |
| `cmpaz`、`cmpinc` | 分量方向 |
| `depmin`、`depmax`、`depmen` | 波形统计量 |

SAC 头不会保存所有 MiniSEED/EPS 元数据。原始编码、记录长度、字节序和详细读取信息保存在 CSV 或原始文件中。

## 11. Warning 和错误

常见 warning：

- `word_order_mismatch`：MiniSEED 声明字节序与实际可解析字节序不一致。
- `steim2_integrity`：Steim2 解压末样点与记录内 `Xn` 校验值不一致，局部样点可能不可靠。

warning 来自原始数据，不一定导致转换失败，也不会被隐藏。真正无法处理的问题记录到 `daily_sac_errors_all_stations.csv`，并使最终检查失败。

Jupyter 的 `Proactor event loop`、`history.sqlite readonly` 或内核权限信息属于 Jupyter 运行环境，不是 EPS 数据 warning。在正常 VSCode 用户环境中通常不会出现；若出现，应检查用户目录和 IPython 目录写权限。

## 12. 缓存与续跑

每个成功台站都会生成 `conversion_state.json`。再次运行时，程序检查：

- 转换程序版本；
- `DATAFILE.LST`、`.LOG` 和所有 EPS 文件的路径、大小、修改时间；
- 清单中每个 SAC 是否存在且字节数正确。

全部一致时直接复用缓存。原始文件变化、LOG 更新、SAC 缺失或尺寸异常时，该台站会自动重新转换。

需要强制重算时，可以更换一个新的输出目录。这样最安全，也不会与旧结果混合。

## 13. 最终完整性检查

程序结束前自动检查：

- 是否存在转换错误；
- 每个台站日是否恰好包含 Z/N/E；
- 每个分量是否为 24 小时；
- 是否存在重复分量记录；
- SAC 是否存在且文件尺寸正确；
- 是否存在清单外的陈旧 SAC；
- 是否残留 `.tmp` 文件。

只有全部通过才显示：

```text
最终检查: PASS
```

## 14. 已验证结果

当前测试数据：

- 3 个台站；
- 90 个三分量台站日；
- 270 个 SAC，Z/N/E 各 90 个；
- 0 个转换错误；
- 0 个尺寸异常；
- 0 个残留临时文件。

三个台站使用 3 个进程，已有 SAC 条件下完整重新解压、切日和合并约 44 秒；缓存续跑约 0.2 秒。全新输出目录还需要实际写入 SAC，时间取决于数据量和磁盘速度。
