# gstreamer-rga / gst-rga

`gstreamer-rga` 是基于 Rockchip **RGA** 硬件的 GStreamer 插件，为瑞芯微 SoC (RK3588/RK356x/…) 提供硬件加速的 2D 色彩空间转换和缩放功能。

RGA 是瑞芯微的 2D 加速引擎，可执行 BLIT、调整大小、旋转和像素格式转换等操作。

> **状态：** 项目状态：实验性，但已在 RK3588 上测试，处理 6 路 1080p30 视频时，RGA3 core0/1 占用率均约 88 %。

## 目录

- [gstreamer-rga / gst-rga](#gstreamer-rga--gst-rga)
  - [目录](#目录)
  - [特性](#特性)
  - [环境要求](#环境要求)
  - [编译与安装](#编译与安装)
  - [应用源码补丁](#应用源码补丁)
  - [快速体验](#快速体验)
  - [高级用法](#高级用法)
    - [core-mask 属性](#core-mask-属性)
    - [多路流压力测试](#多路流压力测试)
  - [最佳实践](#最佳实践)
  - [故障排除](#故障排除)
  - [鸣谢](#鸣谢)
  - [许可证](#许可证)

## 特性

- **色彩空间转换**：在 NV12/NV21/I420/YV12 等 YUV 与 RGB/BGR/BGRA/RGBA 等格式之间互转。
- **图像缩放**：输入分辨率最高 8192x8192，输出最高 4096×4096（RGA 硬件限制）。
- **多流并行**：在 RK3588 上通过 6 路 1080p30 解码 + 转换实测。
- **运行时核心选择**：`core-mask` 属性可绑定到 RGA3 / RGA2 指定核心。
- **零拷贝 DMA‑BUF**：若上游分配器提供 dmabuf FD，可直接映射避免 memcpy。

## 环境要求

| 组件          | 最低版本         | 说明                                |
| ------------- | ---------------- | ----------------------------------- |
| GStreamer     | 1.16             | 建议 1.18 及以上                    |
| librga        | ≥ v2.2.0         | 提供多核心调度与新版掩码            |
| Meson / Ninja | ≥ 1.3.2 / 1.11.1 | 构建系统                            |
| Rockchip 内核 | ≥ 5.10           | 启用 RGA3 IOMMU，含 `multi_rga`驱动 |

## 编译与安装

```bash
# 克隆源码
$ git clone https://github.com/corenel/gstreamer-rga.git && cd gstreamer-rga

# 配置（默认安装到 /usr/local）
$ meson setup build
# 或者无 root 安装到用户目录：
$ meson setup --prefix "$HOME/.local" build

# 编译
$ ninja -C build

# 安装（若安装到用户目录可省略 sudo）
$ sudo ninja -C build install

# 设置插件搜索路径（仅用户目录安装需要）
$ export GST_PLUGIN_PATH_1_0="$HOME/.local/lib/$(uname -m)-linux-gnu/gstreamer-1.0"

# 清理 GStreamer 缓存并验证
$ rm -rf ~/.cache/gstreamer-1.0/*
$ gst-inspect-1.0 rgavideoconvert | grep "RgaVidConv"

Factory Details:
  Rank                     primary (256)
  Long-name                RgaVidConv Plugin
  Klass                    Generic
  Description              Converts video from one colorspace to another & Resizes via Rockchip RGA
  Author                   http://github.com/corenel/gstreamer-rga

Plugin Details:
  Name                     rgavideoconvert
  Description              video Colorspace conversion & scaler
  Filename                 /usr/lib/aarch64-linux-gnu/gstreamer-1.0/libgstrgavideoconvert.so
  Version                  0.1.0
  License                  MIT/X11
  Source module            gst-rga
  Binary package           gstreamer-rga
  Origin URL               https://github.com/corenel/gstreamer-rga.git

GObject
 +----GInitiallyUnowned
       +----GstObject
             +----GstElement
                   +----GstBaseTransform
                         +----GstVideoFilter
                               +----GstRgaVideoConvert

Pad Templates:
  SINK template: 'sink'
    Availability: Always
    Capabilities:
      video/x-raw
                 format: { (string)I420, (string)YV12, (string)NV12, (string)NV21, (string)Y42B, (string)NV16, (string)NV61, (string)RGB16, (string)RGB15, (string)BGR, (string)RGB, (string)BGRA, (string)RGBA, (string)BGRx, (string)RGBx }
                  width: [ 1, 8192 ]
                 height: [ 1, 8192 ]
              framerate: [ 0/1, 2147483647/1 ]

  SRC template: 'src'
    Availability: Always
    Capabilities:
      video/x-raw
                 format: { (string)I420, (string)YV12, (string)NV12, (string)NV21, (string)Y42B, (string)NV16, (string)NV61, (string)RGB16, (string)RGB15, (string)BGR, (string)RGB, (string)BGRA, (string)RGBA, (string)BGRx, (string)RGBx }
                  width: [ 1, 4096 ]
                 height: [ 1, 4096 ]
              framerate: [ 0/1, 2147483647/1 ]

Element has no clocking capabilities.
Element has no URI handling capabilities.

Pads:
  SINK: 'sink'
    Pad Template: 'sink'
    Pad Template: 'sink'
  SRC: 'src'
    Pad Template: 'src'

Element Properties:

  core-mask           : Select which RGA core(s) to use (bit-mask)
                        flags: readable, writable
                        Flags "GstRgaCoreMask" Default: 0x00000000, "(none)"
                           (0x00000001): auto             - auto
                           (0x00000001): rga3_core0       - rga3_core0
                           (0x00000002): rga3_core1       - rga3_core1
                           (0x00000004): rga2_core0       - rga2_core0
                           (0x00000003): rga3             - rga3
                           (0x00000004): rga2             - rga2

  name                : The name of the object
                        flags: readable, writable
                        String. Default: "rgavideoconvert0"

  parent              : The parent of the object
                        flags: readable, writable
                        Object of type "GstObject"

  qos                 : Handle Quality-of-Service events
                        flags: readable, writable
                        Boolean. Default: true
```

## 应用源码补丁

仓库提供的
[`0001-dmabuf-memory-import-and-rga-core-selection.patch`](patches/0001-dmabuf-memory-import-and-rga-core-selection.patch)
适用于原仓库提交 `223ecb2` 的基线源码。补丁只包含
`plugins/gstrgavideoconvert.c` 和 `plugins/gstrgavideoconvert.h` 的改动，不包含补丁文件本身或文档改动。

### 从新仓库获取

```bash
git clone https://github.com/rrrrio/gstreamer-rga.git
cd gstreamer-rga
PATCH_FILE="$PWD/patches/0001-dmabuf-memory-import-and-rga-core-selection.patch"
git apply --check "$PATCH_FILE"
git apply "$PATCH_FILE"
```

新仓库已经包含补丁文件，直接使用仓库内的 `PATCH_FILE` 路径即可，不需要校验提交号。

### 从原仓库获取

```bash
git clone --branch master https://github.com/corenel/gstreamer-rga.git gstreamer-rga-original
cd gstreamer-rga-original
# 确认使用补丁要求的原仓库提交
git switch --detach 223ecb2
test "$(git rev-parse --short HEAD)" = "223ecb2"

# PATCH_FILE 必须指向从新仓库获取的补丁文件
PATCH_FILE="/absolute/path/to/gstreamer-rga/patches/0001-dmabuf-memory-import-and-rga-core-selection.patch"
git apply --check "$PATCH_FILE"
git apply "$PATCH_FILE"
```

两种来源应用补丁后，执行编译和安装：

```bash
git status --short
meson setup build
ninja -C build
sudo ninja -C build install
```

若从原仓库获取源码，必须将 `PATCH_FILE` 替换为补丁文件的实际绝对路径。应用后按以下步骤验证：

```bash
# 确认补丁只产生预期源码改动，且没有空白错误
git diff --stat
git diff --check

# 确认插件已注册，并检查 pad caps 中是否包含 video/x-raw(memory:DMABuf)
gst-inspect-1.0 rgavideoconvert

# 运行最小转换管线，成功结束即表示基本转换路径可用
gst-launch-1.0 -e videotestsrc num-buffers=10 ! \
  video/x-raw,width=1920,height=1080,format=NV12 ! \
  rgavideoconvert ! video/x-raw,width=640,height=480,format=BGR ! fakesink
```

安装后直接确认 GStreamer 加载的插件包含本补丁新增的代码。由于插件版本号没有变化，不能只检查版本号：

```bash
installed_plugin="$(gst-inspect-1.0 rgavideoconvert \
  | sed -n 's/^  Filename[[:space:]]*//p')"
test -n "$installed_plugin" && test -f "$installed_plugin"
gst-inspect-1.0 rgavideoconvert \
  | grep -F 'video/x-raw(memory:DMABuf)'
strings "$installed_plugin" | grep -F 'memory path='
echo "installed plugin: $installed_plugin"
```

上述两个 `grep` 都成功，表示安装文件已经包含 DMABUF caps 和内存路径日志逻辑；旧版本
插件不会出现这些内容。如果路径指向旧安装目录，请先设置正确的 `GST_PLUGIN_PATH_1_0`，
清理 `~/.cache/gstreamer-1.0/` 后重新执行 `gst-inspect-1.0`。

若上游或下游提供 DMABUF 缓冲区，可使用以下命令观察实际内存路径：

```bash
GST_DEBUG="rgavideoconvert:6" gst-launch-1.0 -e <你的 DMABUF 视频管线>
```

日志中的 `memory path=dmabuf` 表示使用了 DMABUF 导入；`memory path=host-import`
表示使用了主机内存导入。使用
`git apply -R "$PATCH_FILE"`
可以回滚补丁。若工作树已经包含相同源码改动，请不要重复应用补丁。

上述管线需要 Rockchip 设备节点 `/dev/rga`。如果日志出现
`failed to open /dev/rga`，请在目标开发板或已正确加载 RGA 驱动的环境中执行运行时验证；
补丁本身仍可在无 RGA 设备的环境中完成应用检查和编译检查。

补丁文件 SHA-256：
`b9bfeb23862d16c624fa92e01a8611299b453d86dfc6c4245227862ec83a60f1`。

## 快速体验

```bash
# NV12 1080p → 640×480 BGR（自动调度核心）
gst-launch-1.0 videotestsrc ! \
  video/x-raw,width=1920,height=1080,format=NV12 ! \
  rgavideoconvert ! \
  video/x-raw,width=640,height=480,format=BGR ! fakesink

# 仅使用 RGA3，避开 RGA2 32 位限制
gst-launch-1.0 filesrc location=test.h264 ! h264parse ! mppvideodec \
  ! rgavideoconvert core-mask=rga3 \
  ! video/x-raw,width=1280,height=720,format=BGRx ! fakesink
```

## 高级用法

### core-mask 属性

| 字符串值      | 掩码位                     | 说明                 |
| ------------- | -------------------------- | -------------------- |
| `auto` (默认) | 0                          | 交由 librga 自行调度 |
| `rga3`        | RGA3\_CORE0 \| RGA3\_CORE1 | 64 位双核            |
| `rga2`        | RGA2\_CORE0                | 32 位核心            |
| `rga3_core0`  | 单核                       |                      |
| `rga3_core1`  | 单核                       |                      |
| `rga2_core0`  | 单核                       |                      |

使用示例：`… ! rgavideoconvert core-mask=rga3 ! …`

### 多路流压力测试

```bash
# 生成测试文件（1080p NV12 → H.264）
gst-launch-1.0 videotestsrc num-buffers=3000 ! \
  video/x-raw,width=1920,height=1080,format=NV12 ! \
  mpph264enc ! h264parse ! filesink location=test.h264

# 运行 6 路并行
GST_DEBUG="GST_TRACER:7" \
GST_TRACERS="cpuusage" \
  gst-launch-1.0 -e filesrc location=test.h264 ! h264parse ! tee name=t \
    $(for i in $(seq 1 6); do echo "t. ! queue ! mppvideodec ! rgavideoconvert core-mask=rga3 \
      ! video/x-raw,width=640,height=480,format=BGR ! queue ! fakesink sync=false "; done)

# 监控 RGA 负载（另一个终端）
watch -n 0.5 cat /sys/kernel/debug/rkrga/load
```

## 最佳实践

1. **大于 4 GB 内存的板卡优先使用 RGA3**，RGA2 仅能访问 32‑bit 物理地址。
2. 如需使用 RGA2，请确保上游缓冲区带有 **DMA32/IOMMU** 标志或限制内核低地址分配。
3. 在解码器与 `rgavideoconvert` 之间插入 **`queue`**，提升并行度与平滑度。

## 故障排除

| 现象                                                  | 原因                    | 解决方案                                |
| ----------------------------------------------------- | ----------------------- | --------------------------------------- |
| `swiotlb buffer is full` / `Failed to map attachment` | 高位地址缓冲调度到 RGA2 | 设置 `core-mask=rga3` 或强制 DMA32 分配 |
| `not negotiated`                                      | caps 不匹配             | 检查分辨率（输入≤8192，输出≤4096）      |
| `No such element rgavideoconvert`                     | 插件未被搜索到          | 确认 `GST_PLUGIN_PATH_1_0` 指向安装目录 |

## 鸣谢

- [airockchip/librga](https://github.com/airockchip/librga) – RGA 官方库。
- [higithubhi/gstreamer-rgaconvert](https://github.com/higithubhi/gstreamer-rgaconvert) – 最初的 GStreamer RGA 插件。

## 许可证

MIT – 详见 [LICENSE](LICENSE)。
