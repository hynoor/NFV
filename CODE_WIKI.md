# NFV-Tree 项目 Code Wiki

> Network Filesystem Validator — 一个用于模拟 E2E 用户场景、操作文件树 / 块设备 / 文件锁 / ADS 流的 Python 库。
> 版本: 2.1 | 作者: Hang Deng | 许可证: MIT

---

## 1. 项目概览

### 1.1 项目定位

NFV-Tree 是一个**跨平台的文件系统 I/O 测试与操作库**（Linux / Windows），核心能力包括：

- **文件树管理**：按「宽度 × 深度」构建多级目录结构，可动态创建 / 裁剪 / 销毁其中的文件。
- **文件级 I/O**：支持以定制的数据模式、偏移策略（顺序 / 倒序 / 随机）、I/O 粒度对文件进行覆写、读取、校验。
- **数据模式定制**：内置 `random / fixed / hex / bit / compress` 等模式，并可通过 `compound_pattern` 组合成复杂模式。
- **块设备 I/O**：对 raw disk（例如 `/dev/mapper/mpathX`）直接进行扇区级读写，支持 direct I/O。
- **字节范围锁（Byte-Range Lock）**：在 POSIX（`fcntl`）与 Windows（`msvcrt`）平台下提供统一的加锁 API，支持多锁管理器。
- **Alternate Data Stream (ADS)**：面向 NTFS / CIFS 的备用数据流进行创建 / 覆写 / 删除。

### 1.2 典型使用场景

- NFS / SMB 文件系统的压力测试与正确性验证
- 存储阵列 / 块设备的端到端 I/O 正确性测试
- 字节范围锁的竞争与并发场景模拟
- 压缩数据 / 定制比特流写入场景

### 1.3 仓库目录结构

```
/workspace
├── nfv_tree/                     # 主包目录
│   ├── nfvtree.py                # 核心模块（文件树/文件/I/O策略/锁）
│   └── nfvblock.py               # 块设备模块
├── examples/                     # 示例脚本
│   ├── basic_tree_manual.py      # 文件树与定制数据模式演示
│   ├── block_demo.py             # 块设备 I/O 演示
│   └── file_lock.py              # 文件锁演示
├── setup.py                      # 打包配置
└── README.md                     # 项目说明
```

---

## 2. 运行环境与安装

### 2.1 运行要求

| 项目 | 要求 |
|------|------|
| Python | 3.6 及以上 |
| 操作系统 | Linux（POSIX）/ Windows（NT） |
| 权限 | 进行块设备 / 文件锁测试时需要相应权限 |

### 2.2 依赖

**标准库依赖**（无需额外 pip 安装）：

- `os / sys / re / copy / time / logging / hashlib / string`
- `random.Random, random.randint, random.shuffle`
- `shutil.copyfile, shutil.move, shutil.rmtree`
- `os.path.*`
- `collections.defaultdict, collections`
- `itertools.cycle`
- `struct`
- POSIX: `fcntl`（仅 Linux/macOS）
- NT: `msvcrt`（仅 Windows）
- `mmap`（块设备 direct I/O）

### 2.3 安装

```bash
# PyPI 方式
python -m pip install nfv_tree

# 或本地源码安装
cd /workspace
python setup.py install
```

### 2.4 导入方式

```python
from nfv_tree.nfvtree import NfvTree, NfvFile, NfvIoTactic, NfvLockManager, NfvLock
from nfv_tree.nfvblock import NfvBlock
```

---

## 3. 整体架构

### 3.1 模块职责图

```
┌────────────────────────────────────────────────────────────┐
│                        nfv_tree 包                          │
├────────────────────────────────────────────────────────────┤
│  nfvtree.py  (核心模块)                                     │
│  ├─ NfvTree          文件树（目录+多文件集合）                │
│  ├─ NfvFile          文件对象（可独立存在或挂入 NfvTree）     │
│  ├─ NfvIoTactic      I/O 策略（数据模式/seek 模式/io 大小）  │
│  ├─ NfvAdsStream     备用数据流（继承自 NfvFile）            │
│  ├─ NfvLockManager   锁管理器（多锁统一管理）                │
│  └─ NfvLock          单字节范围锁对象                        │
│                                                            │
│  nfvblock.py  (块设备模块)                                  │
│  └─ NfvBlock         继承 NfvFile，面向块设备 I/O            │
└────────────────────────────────────────────────────────────┘
```

### 3.2 核心对象协作关系

```
 NfvTree (1)
   ├── 目录结构（由 tree_width × tree_depth 决定）
   ├── NfvFile (0..N)  ← 每个文件挂一个 NfvIoTactic
   │      ├── NfvAdsStream (0..N)
   │      └── NfvLockManager (0..1) → 持有 NfvLock (1..N)
   └── NfvIoTactic (0..1)  ← 树级默认 tactic
         └── data_pattern / seek_type / io_size

 NfvBlock
   └── NfvIoTactic  ← 用于块级 I/O
```

### 3.3 顶层 API 概览

| 能力 | 主要入口类 | 关键方法 |
|------|-----------|---------|
| 文件树构建/销毁 | `NfvTree` | `__init__ / new / load_tree / tailor / create_file / remove_file / overwrite / read / checksum / clear_file / wipe` |
| 文件级操作 | `NfvFile` | `__init__ / new / load_file / overwrite / read / checksum / copy / rename / remove / create_ads / overwrite_ads / remove_ads` |
| I/O 策略 | `NfvIoTactic` | `set_property / get_property / set_data_pattern / get_data_pattern / clear_data_pattern / seek_to` |
| 数据模式构造（静态） | `NfvIoTactic.*_pattern` | `fixed_pattern / random_pattern / hex_pattern / bit_pattern / compress_pattern / compound_pattern` |
| 锁管理器 | `NfvLockManager` | `add_lock / remove_lock / attach / detach / feed_lock / deploy_lock / wipe_lock / locator` |
| 单个锁 | `NfvLock` | `attach / detach / on / off / is_attached / is_locked / get_property / wipe` |
| 块设备 | `NfvBlock` | `__init__ / set_iotactic / io` |

---

## 4. 模块与类详细说明

> 所有源码位于 `/workspace/nfv_tree/nfvtree.py` 与 `/workspace/nfv_tree/nfvblock.py`。

### 4.1 `NfvTree`（文件树）

**位置**: [nfvtree.py:49](file:///workspace/nfv_tree/nfvtree.py#L49-L426)

**职责**：管理一个以 `tree_root` 为根的多级目录 + 批量文件集合，对外提供文件创建 / 裁剪 / 复制 / 重命名 / 覆写 / 读 / 校验 / 销毁等操作。

**关键属性（`__slots__`）**:

| 字段 | 含义 |
|------|------|
| `_root` | 根目录路径 |
| `_width` | 树的每层目录数（每层同级子目录个数） |
| `_depth` | 树的层级深度 |
| `_files` | 持有 `NfvFile` 对象的 `set` |
| `_dirs` | 所有子目录路径的 `set` |
| `_treesize` | 所有文件总大小（字节） |
| `_iotactic` | 默认 `NfvIoTactic` 对象 |

**构造函数 `__init__(tree_root, tree_width=0, tree_depth=0, dir_length=8, io_tactic=None)`**:

- 若 `tree_root` 已存在：调用 `load_tree` 载入既有目录中的文件
- 否则：调用 `new` 按 `tree_width × tree_depth` 新创建目录结构
- 未显式给出 `io_tactic` 时，内部自动创建一个默认 `NfvIoTactic()`

**主要方法**：

| 方法 | 作用 |
|------|------|
| `new(dir, tree_width, tree_depth)` | 递归地创建 `tree_width` 个目录，再递归一层到 `tree_depth` |
| `load_tree(tree_root)` | 递归扫描现有目录，将文件挂入 `NfvFile` 对象，同时恢复 `_width / _depth` 估算 |
| `create_file(number=1, size='8K', io_tactic=None)` | 在现有目录内循环创建 `number` 个文件，大小由 `size` 控制 |
| `tailor(file_number, file_size='8k')` | 将文件数量精确调整到 `file_number`（自动增删） |
| `remove_file(number=1)` | 从集合中随机弹出 `number` 个文件对象并删除 |
| `set_tactic(io_tactic)` | 给树（及其所有文件）替换 I/O 策略 |
| `overwrite()` / `read()` / `checksum()` | 批量对树内文件进行覆写 / 读 / MD5 校验 |
| `copy(dest_tree, name_length=8, name_seed=None)` | 复制整棵树到新路径；`dest_tree=None` 时仅在原树内复制文件 |
| `rename(name_seed, name_length=8)` | 对树内全部文件随机重命名 |
| `truncate(target_size)` / `append(delta)` | 调整每个文件的大小（`append` 当前为占位实现） |
| `clear_file()` | 清空树中所有磁盘文件 |
| `wipe()` | 递归删除整个树（目录+文件）并释放对象 |
| `update()` | 刷新 `_treesize` 计数 |

**迭代器**：`for f in mytree` 遍历所有 `NfvFile` 对象。

---

### 4.2 `NfvFile`（文件）

**位置**: [nfvtree.py:429](file:///workspace/nfv_tree/nfvtree.py#L429-L726)

**职责**：代表一个真实的磁盘文件，实现面向单文件的 I/O 操作。

**关键属性（`__slots__`）**:

| 字段 | 含义 |
|------|------|
| `_path` | 文件路径 |
| `_size` | 文件字节大小（`convert_size` 的结果） |
| `_dir / _name` | 父目录 / 文件名（自动从 `_path` 切分） |
| `_checksum` | MD5 校验结果缓存 |
| `_iotactic` | 关联的 `NfvIoTactic` |
| `_adsstreams` | 备用 ADS 流集合 `dict` |
| `_locks` | 直接挂在文件上的锁集合（也可通过 `NfvLockManager` 管理） |

**关键方法**：

| 方法 | 作用 |
|------|------|
| `new(open_mode='create')` | 创建文件内容 —— 使用 `self._iotactic.seek_to` 产生偏移序列，以 `io_size` 为粒度写入 `get_data_pattern()` 数据，最后若 `_datacheck=True` 则回读校验 |
| `load_file(path)` | 仅从磁盘读取 `size` / `dir` / `name`，不产生 I/O |
| `overwrite()` | 以 `overwrite` 模式重走 `new()` |
| `read()` | 以 tactic 设定的偏移 / 粒度顺序读取整个文件 |
| `checksum(chunk_size=4096)` | 计算并返回 MD5 十六进制摘要 |
| `copy(dest_path, name_length, name_seed)` | 深拷贝 + `shutil.copyfile` |
| `rename(name_length, name_seed)` | 调用 `random_string` 生成随机名并重命名 |
| `truncate(target_size)` | 截断到目标大小（使用 `truncate(size)`） |
| `remove()` | `os.remove` 删除文件 |
| `create_ads(streams, size='8k')` | 创建备用数据流（NTFS 下形如 `path:stream`） |
| `overwrite_ads(streams, size='8k')` | 覆写既有 ADS 流 |
| `remove_ads(streams)` | 删除指定 ADS 流 |

**类静态属性** `_io_check_db`：`defaultdict`，用于 `_datacheck=True` 场景下的数据回读校验键。

---

### 4.3 `NfvIoTactic`（I/O 策略）

**位置**: [nfvtree.py:728](file:///workspace/nfv_tree/nfvtree.py#L728-L1059)

**职责**：定义 I/O 的三个核心维度：

1. **数据模式 data_pattern**：文件里写入的是什么（随机 / 固定 / hex / bit / 组合模式）
2. **定位策略 seek_type**：写入的顺序是什么（sequencial / reverse / random）
3. **I/O 粒度 io_size**：每次 I/O 的字节数

**关键属性（`__slots__`）**:

| 字段 | 含义 |
|------|------|
| `_iosize` | 每次 I/O 粒度（字节） |
| `_datapattern` | 模式名：`fixed / random / bit / hex` |
| `_seek` | 定位模式：`sequencial / reverse / random` |
| `_data` | 当前模式对应的数据字节流（bytes） |
| `_datacheck` | 是否立刻回读校验（`bool`） |
| `_ioregions` | I/O 区间列表（当前实现未深度使用） |

**构造参数**：

```python
NfvIoTactic(io_size='8k',
            data_pattern='fixed',
            seek_type='sequencial',
            data_check=True,
            io_regions=[[0,0]])
```

**核心方法**：

| 方法 | 作用 |
|------|------|
| `set_property(attrs)` | 以 `dict` 形式批量设置 `io_size / data_pattern / seek_type / data_check` |
| `get_property(name)` | 查询属性；传 `None` 返回全部 |
| `set_data_pattern(data)` | 用自定义 bytes 替换内部数据模板，并把 `_iosize` 调整为 `len(data)` |
| `get_data_pattern()` | 返回当前数据模板（`random` 模式下每次重新生成） |
| `clear_data_pattern()` | 清空 `_data` |
| `seek_to(start_offset=0, stop_offset=None, file_size=None)` | **核心生成器**，按 `_seek` 策略产生 I/O 偏移序列 |

**数据模式生成（静态方法）**：

| 方法 | 作用 |
|------|------|
| `fixed_pattern(pattern, io_size='8k')` | 以固定字符串为模板，循环填充到 `io_size` 长度 |
| `random_pattern(io_size='8k')` | 调用 `get_rand_buffer` 生成随机字节 |
| `hex_pattern(hex_value='00', io_size='8k')` | 以 `hex_value` 为模板填充，例如 `'ff'` 得到全 0xff |
| `bit_pattern(bits='00000000', io_size='8k')` | 把一个 8-bit 字符串转为字节后循环填充 |
| `compress_pattern(compress_ratio, io_size, chunk)` | 构建 `(随机数据 + 可压缩字符)` 的组合模式，用于压缩率敏感测试 |
| `compound_pattern(container, pattern_func, *args, **kwargs)` | 追加生成 —— 把 `pattern_func(...)` 的结果拼到 `container` 上 |
| `get_rand_buffer(size, buffer)` | 从 `_datagranary`（1MB 随机数据种子）中随机切片生成指定长度的随机 bytes |
| `bits2byte(binary)` | 把二进制字符串转为单个 byte |

**`seek_to` 算法要点**：

- 首先根据 `file_size // _iosize` 计算需要多少次 I/O，以及 `remainder` 补零长度
- 对 `sequencial`：从 0 到 numwrite 顺序产生 `idx * _iosize`
- 对 `reverse`：从 numwrite 倒着数回来
- 对 `random`：按 1,000,000 为一个「切片」，每个切片内部 shuffle 后 yield，避免一次性占用过多内存

---

### 4.4 `NfvAdsStream`（备用数据流）

**位置**: [nfvtree.py:1062](file:///workspace/nfv_tree/nfvtree.py#L1062-L1071)

**继承自**：`NfvFile`

**说明**：在 Windows / NTFS / CIFS 下，一个文件可以挂 `file:stream` 形式的备用数据流。该类与 `NfvFile` 使用完全相同的 I/O 语义，仅路径带冒号后缀。由 `NfvFile.create_ads()` 内部实例化。

---

### 4.5 `NfvLockManager`（锁管理器）

**位置**: [nfvtree.py:1125](file:///workspace/nfv_tree/nfvtree.py#L1125-L1346)

**职责**：统一管理一个文件上的多个 `NfvLock`，支持两种批量生成模式：

- `feed_lock(...)`：生成器模式，按需产生一个锁（配合 `next()` 使用）
- `deploy_lock(...)`：一次性按策略产生所有锁

**关键属性**：

| 字段 | 含义 |
|------|------|
| `_file` | 挂接的 `NfvFile` 对象 |
| `_repository` | 锁对象集合 `set` |
| `_isattached` | 是否已挂到文件上 |

**主要方法**：

| 方法 | 作用 |
|------|------|
| `add_lock(lock)` / `remove_lock(lock)` | 增删单个锁对象 |
| `attach(file)` / `detach()` | 把管理器（及其托管锁）挂/脱一个 `NfvFile` |
| `feed_lock(start, length, step, end, mode, data)` | 按 `locator` 策略逐个 yield `NfvLock` |
| `deploy_lock(start, step, length, stop, mode, data)` | 一次生成全部锁 |
| `locator(file_size, start, lock_length, step, stop)` | 计算锁的 `(offset, length)` 序列 |
| `wipe_lock()` | 解锁并清空全部锁 |
| `__iter__` | 遍历所有锁 |

**`locator` 算法要点**：
- 以 `(start + i*(length+interval))` 为每个锁的起始偏移
- 自动对超出文件长度的情况做截断
- 当 `step=0` 或使用 NT 平台时，相邻锁连续

---

### 4.6 `NfvLock`（字节范围锁）

**位置**: [nfvtree.py:1349](file:///workspace/nfv_tree/nfvtree.py#L1349-L1600)

**职责**：代表单个 `(offset, length)` 字节范围的锁，内部根据操作系统选择 POSIX `fcntl` 或 Windows `msvcrt`。

**关键属性（`__slots__`）**:

| 字段 | 含义 |
|------|------|
| `_filepath / _filehandle` | 被锁文件的路径 & 打开句柄 |
| `_startoffset / _stopoffset / _length` | 锁的字节范围 |
| `_mode` | 加锁模式（见下） |
| `_data` | 可选 —— 写入锁区域的数据，用于数据正确性校验 |
| `_islocked / _isattached` | 当前状态 |
| `_id` | 锁 ID，默认等于 `_startoffset` |

**加锁模式**：

| mode | POSIX 行为 | Windows 行为 |
|------|-----------|--------------|
| `exclusive` | `F_WRLCK + F_SETLK`（非阻塞写锁） | `msvcrt.LK_NBLCK` |
| `exclusive_blk` | `F_WRLCK + F_SETLKW`（阻塞写锁） | `msvcrt.LK_LOCK` |
| `exclusive_io` / `exclusive_blk_io` | 加锁后把 `_data` 写入锁区间（带 `truncate`） | 同上，加锁后写 `_data` |
| `shared` | `F_WRLCK + F_SETLKW`（语义与 exclusive_blk 一致，建议自行扩展） | `msvcrt.LK_NBRLCK` |
| `unlock` | `F_UNLCK + F_SETLK` | `msvcrt.LK_UNLCK` |

**主要方法**：

| 方法 | 作用 |
|------|------|
| `attach(file)` | 打开文件句柄，记录关联关系 |
| `detach()` | 关闭句柄，解除关联（需先 `off`） |
| `on()` | 执行 `_posix_lock / _nt_lock`，把 `_islocked` 置 True |
| `off()` | 执行 unlock |
| `wipe()` | 若已加锁先 `off`，否则 `detach` |
| `is_attached()` / `is_locked()` / `get_property(name)` | 状态查询 |

**注意**：锁未被 attach 之前无法 `on`；锁处于 `_islocked=True` 状态无法 `detach`。

---

### 4.7 `NfvBlock`（块设备 I/O）

**位置**: [nfvblock.py:14](file:///workspace/nfv_tree/nfvblock.py#L14-L123)

**继承自**：`NfvFile`

**职责**：对 raw block device（例如 Linux 的 `/dev/mapper/mpathX`）直接扇区级 I/O。

**关键属性（`__slots__`）**:

| 字段 | 含义 |
|------|------|
| `_path` | 块设备路径 |
| `_size` | 通过 `statvfs().f_bsize * f_blocks` 自动估算的设备容量 |
| `_name` | 可选昵称（默认 `'RestineLun'`） |
| `_iotactic` | 读写策略 |

**主要方法**：

| 方法 | 作用 |
|------|------|
| `set_iotactic(io_tactic)` | 替换 I/O 策略 |
| `io(operation='write', direct=False, start_offset=0, stop_offset=0)` | **核心生成器**，按 tactic 对块设备进行 `read` 或 `write`；`direct=True` 时以 `os.O_DIRECT` 打开并用 `mmap` 构造 512 字节对齐 buffer |

**返回值**：每次 yield 返回当次 I/O 的字节数，便于外部累加与进度显示。

---

## 5. 工具函数

全部定义在 [nfvtree.py 的末尾](file:///workspace/nfv_tree/nfvtree.py#L1601-L1741)

| 函数 | 作用 |
|------|------|
| `random_string(size=8, seed=None)` | 生成指定长度的随机字符串（字母+数字），可指定字符集 seed |
| `convert_size(raw_size)` | 解析 `'8k' / '1m' / '2G'` 为字节数，单位支持 `b/k/m/g/t/p`（1024 进制） |
| `encipher_data(data, store=None)` | 用 MD5 对数据做摘要；若 `store` 给出则写入字典用于后续回查 |
| `string_to_list(string)` | 把 `'stream1-stream10, newstream'` 这类字符串展开为完整名字列表（用于 ADS / 锁命名） |

注意：`random_string` 定义了两次，后一次覆盖前一次。

---

## 6. 依赖关系图

```
               +-----------------+
               |  nfv_tree/      |
               |  __init__.py    |  (空，隐式包)
               +--------+--------+
                        |
          +-------------+--------------+
          |                            |
+---------v----------+       +---------v---------+
| nfvtree.py         |       | nfvblock.py       |
|   - NfvTree        |<------+   - NfvBlock      |
|   - NfvFile        |  继承  |   使用 NfvFile 的|
|   - NfvAdsStream   |       |   静态工具函数     |
|   - NfvIoTactic    |       +-------------------+
|   - NfvLockManager |
|   - NfvLock        |
|   - (工具函数)      |
+--------------------+
     导入: os / sys / re / copy / time / logging / hashlib / string
           random / shutil / os.path / collections / itertools
           fcntl (POSIX) 或 msvcrt (NT)
           struct
```

- 块设备模块 `nfvblock.py` 通过 `from nfv_tree.nfvtree import ...` 复用核心数据结构。
- 无第三方依赖，所有模块均为 Python 标准库。

---

## 7. 典型使用流程

### 7.1 场景 A：构建一棵文件树并批量覆写（随机数据 / 随机 seek）

```python
from nfv_tree.nfvtree import NfvTree, NfvIoTactic

# 1. 构建目录结构
tree = NfvTree(tree_root="/tmp/testtree", tree_width=3, tree_depth=2)

# 2. 设置 I/O 策略
tactic = NfvIoTactic(io_size='4k', data_pattern='random', seek_type='random')
tree.set_tactic(tactic)

# 3. 创建 100 个 1MB 文件
tree.create_file(number=100, size='1m')

# 4. 覆写 / 读取 / 校验
tree.overwrite()
tree.read()
tree.checksum()

# 5. 裁剪到 30 个
tree.tailor(file_number=30)

# 6. 清理
tree.wipe()
```

### 7.2 场景 B：定制组合数据模式

```python
from nfv_tree.nfvtree import NfvTree, NfvIoTactic

dp1 = NfvIoTactic.compress_pattern(compress_ratio=90, io_size='80k', chunk=10)
dp2 = NfvIoTactic.hex_pattern(hex_value='00', io_size='10k')
dp3 = NfvIoTactic.bit_pattern(bits='10000001', io_size='20k')
dp  = dp1 + dp2 + dp3

iot = NfvIoTactic()
iot.set_data_pattern(dp)

tree = NfvTree(tree_root="/tmp/testtree", io_tactic=iot)
tree.tailor(file_number=100, file_size='1M')
```

### 7.3 场景 C：单文件上创建 10 个字节范围锁

```python
from nfv_tree.nfvtree import NfvFile, NfvIoTactic, NfvLockManager

myfile = NfvFile(path="/tmp/lockfile", size='8k', io_tactic=NfvIoTactic())

lckmgr = NfvLockManager()
lckmgr.attach(myfile)

producelock = lckmgr.feed_lock(length=10, mode='exclusive')
for _ in range(10):
    next(producelock)

for lck in lckmgr:
    lck.on()

# 保留 10 秒 ...
import time; time.sleep(10)

for lck in lckmgr:
    lck.off()

lckmgr.wipe_lock()
```

### 7.4 场景 D：块设备 I/O（Linux，需 root 权限）

```python
from nfv_tree.nfvtree import NfvIoTactic
from nfv_tree.nfvblock import NfvBlock

blk = NfvBlock(path="/dev/mapper/mpathca")
tactic = NfvIoTactic(io_size='4k', data_pattern='random')
blk.set_iotactic(tactic)

total = 0
for size in blk.io(operation='write', start_offset='900k', stop_offset='133300k'):
    total += size
print("Total wrote:", total)
```

---

## 8. 示例脚本

| 脚本 | 内容 |
|------|------|
| [basic_tree_manual.py](file:///workspace/examples/basic_tree_manual.py) | `create_tree()` — 建树+批量建文件+删除；`tailor_tree()` — 动态增删文件；`customize_data_pattern()` — 组合数据模式 |
| [block_demo.py](file:///workspace/examples/block_demo.py) | 对 raw disk 以 4K 随机模式写入 900KB~133MB 范围 |
| [file_lock.py](file:///workspace/examples/file_lock.py) | `create_10_lock_on_single_file()` 单文件多锁；`create_1_lock_on_10_files()` 多文件单锁 |

---

## 9. 关键设计点与实现注意事项

1. **文件树「宽度 × 深度」结构**：由 `NfvTree.new()` 递归实现，在加载既有目录时通过 `dive_dir` 反向推断 depth。
2. **I/O 三元组（模式 × 定位 × 粒度）**：`NfvIoTactic` 是所有 I/O 的「策略层」，上层（`NfvFile.new/read/overwrite`、`NfvBlock.io`）仅调度。
3. **定位序列 `seek_to` 的 generator 化**：避免一次生成百万偏移数组爆内存；random 模式采用「按 1M slice shuffle」降内存。
4. **跨平台锁**：在 `NfvLock` 中根据 `os.name` 自动选择 `_posix_lock / _nt_lock`，暴露统一的 `on/off` 接口。
5. **数据完整性校验**：`_datacheck=True` 时，把每次写入的数据用 MD5 记入 `NfvFile._io_check_db`，并在 `new()` 结束时回读比对。
6. **备用数据流**：继承 `NfvFile`，路径采用 `主路径:流名` 的冒号命名法，复用同一套 I/O。
7. **块设备 direct I/O**：打开时带 `os.O_DIRECT`，并用 `mmap` 分配 512 字节对齐 buffer（Linux raw I/O 对齐要求）。

---

## 10. 已知代码问题与优化建议

> 以下为对源码的静态分析结果，仅供文档参考。

### 10.1 Bug / 陷阱

| 位置 | 问题 |
|------|------|
| `nfvtree.py:628` | `next(index_supplier)` 变量名拼写错误（应为 `indexsupplier`），会在 `read()` 时 `NameError` |
| `nfvtree.py:109` | `NfvTree.new(self, dir, ...)` 中 `dir` 覆盖内置 `dir` 函数 |
| `nfvtree.py:1440 / 1450 / 1455 / 1592` | `NfvLock._posix_lock / _nt_lock / attach` 中使用了未定义的局部变量 `offset`（应为 `self._startoffset`），会在带 `_data` 的加锁路径 `NameError` |
| `nfvtree.py:1290` | `deploy_lock` 调用的是自由函数 `locator(...)`，但实际只存在类方法 `self.locator` —— 该方法会 `NameError` |
| `nfvtree.py:1026` | `seek_to(file_size // self._iosize)` 未做 int 转换，若 io_size 非法可能异常 |
| `nfvtree.py:1624` | `convert_size('123b')` 返回字符串 `number`，而非常见 int，与其他分支不一致 |
| `nfvtree.py:1693` | `random_string` 定义了两次（第二次直接覆盖第一次） |
| `nfvtree.py:1556` | `NfvLock._nt_lock` 中 `fh.read(length)` 读取两次，第二次结果与 `data` 比对，存在逻辑错误（应比对第一次 readdata） |
| `nfvblock.py:84` | `data = self._iotactic._data()` 把 `_data`（bytes）当可调用对象，会 `TypeError` —— 非 direct 路径下应为 `self._iotactic._data` |
| `nfvblock.py:119` | `fd` 在异常路径下可能未赋值（`os.open` 抛异常前）却在 `finally` 中被关闭 —— `UnboundLocalError` 风险 |
| `nfvblock.py:92 / 103 / 111` | `os.lseek(fd, idx, os.SEEK_CUR)` 使用 `SEEK_CUR` 而非 `SEEK_SET`，意味着偏移会「相对上次位置」累加，与注释含义不符；应改为 `os.SEEK_SET` |
| `file_lock.py:2 / 5` | `from nfv_tree.nfvlockmanager ...` 和 `from nfv_tree.utils ...` 实际在仓库中不存在；应改为 `from nfv_tree.nfvtree import NfvLockManager, NfvLock, random_string` |

### 10.2 可优化点

- **类型一致性**：`NfvFile._size` 在 `load_file` 中是 int（`getsize`），在 `__init__` 中也是 int，但 `convert_size` 对 `'x b'` 返回字符串 —— 统一返回 int 更安全。
- **数据检查性能**：`_verify_file` 在大文件 + 小 `_iosize` 下会非常慢（每次 I/O 做一次 MD5 + dict 查询）。
- **异常处理**：多数错误使用 `sys.exit(...)`，对库而言建议改为抛异常。
- **命名一致性**：`overwirte / seek_type / property` 等拼写/命名问题需要统一（例如 README 中出现 `overwirte`）。

---

## 11. 快速命令参考

| 任务 | 代码入口 |
|------|---------|
| 创建文件树 | `NfvTree(tree_root=..., tree_width=..., tree_depth=...)` |
| 批量造文件 | `tree.create_file(number=..., size=...)` / `tree.tailor(file_number=...)` |
| 设 I/O 策略 | `NfvIoTactic(io_size=..., data_pattern=..., seek_type=...)` |
| 造组合数据模式 | `NfvIoTactic.compress_pattern / hex_pattern / bit_pattern / compound_pattern` |
| 覆写/读取/校验 | `tree.overwrite() / tree.read() / tree.checksum()` |
| 复制/重命名树 | `tree.copy(dest_tree=...) / tree.rename()` |
| 清理 | `tree.wipe()` |
| 单文件锁 | `NfvLock(offset, length, mode).attach(file).on()` |
| 多文件锁 | `NfvLockManager().attach(file); for lck in mgr.feed_lock(...): ...` |
| 块设备 I/O | `NfvBlock(path).io(operation='write' or 'read', direct=True/False, start_offset=, stop_offset=)` |

---

## 12. 相关文件速查

| 文件 | 主要内容 | 链接 |
|------|---------|------|
| `nfv_tree/nfvtree.py` | 核心模块（NfvTree / NfvFile / NfvIoTactic / NfvAdsStream / NfvLockManager / NfvLock / 工具函数） | [nfvtree.py](file:///workspace/nfv_tree/nfvtree.py) |
| `nfv_tree/nfvblock.py` | 块设备 I/O（NfvBlock） | [nfvblock.py](file:///workspace/nfv_tree/nfvblock.py) |
| `examples/basic_tree_manual.py` | 文件树与数据模式示例 | [basic_tree_manual.py](file:///workspace/examples/basic_tree_manual.py) |
| `examples/block_demo.py` | 块设备示例 | [block_demo.py](file:///workspace/examples/block_demo.py) |
| `examples/file_lock.py` | 文件锁示例 | [file_lock.py](file:///workspace/examples/file_lock.py) |
| `setup.py` | 打包配置 | [setup.py](file:///workspace/setup.py) |
| `README.md` | 官方说明 | [README.md](file:///workspace/README.md) |

---

*文档最后生成: 基于 `/workspace` 下当前代码快照，静态分析所得。*
