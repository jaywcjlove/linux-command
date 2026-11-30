truncate
===

将文件缩短或扩展到指定大小

## 补充说明

**truncate 命令**用于调整一个或多个文件的长度。缩短文件会丢弃超出目标长度的数据。扩展文件可以形成稀疏文件，新增区域读出的字节值均为 `0`。目标文件不存在时会自动创建，除非指定 `-c`。

### 语法

```shell
truncate [选项] 文件...
```

### 选项

```shell
-c, --no-create         # 跳过不存在的文件
-o, --io-blocks         # 将 SIZE 解释为文件的 I/O 块数，须与 -s 一起使用
-r, --reference=RFILE   # 以参考文件 RFILE 的大小为基准
-s, --size=SIZE         # 设置或调整文件大小
    --help              # 显示帮助信息
    --version           # 显示版本信息
```

### 参数

- `文件`是一个或多个要调整大小的文件。必须指定 `-s` 或 `-r`。如果同时使用 `-r` 和 `-s`，`SIZE` 必须带相对大小前缀，此时以参考文件的大小为基准。
- `SIZE` 默认以字节为单位。`K` 或 `KiB` 表示 1024 字节，`KB` 表示 1000 字节。可在大小前加 `+` 增加、`-` 减少、`<` 限制最大值、`>` 保证最小值、`/` 向下取整到该大小的倍数，或 `%` 向上取整到该大小的倍数。在 shell 中应给带 `<` 或 `>` 的值加引号，以免被解释为重定向。

### 实例

以下示例在新建的临时目录中运行。

```shell
(
  workdir=$(mktemp -d) || exit 1
  cd "$workdir" || exit 1
  truncate -s 1M demo.img           # 创建一个逻辑大小为 1 MiB 的文件
  truncate -s +512K demo.img        # 将文件扩展 512 KiB
  truncate -r demo.img copy.img     # 将 copy.img 的大小设为与 demo.img 相同，不复制数据
  truncate -s '<1M' demo.img        # 若 demo.img 大于 1 MiB，将其缩短至 1 MiB
  truncate -c -s 0 missing.img      # missing.img 不存在时不创建它
)
```

更多信息见 [GNU Coreutils 手册](https://www.gnu.org/software/coreutils/manual/html_node/truncate-invocation.html)。
