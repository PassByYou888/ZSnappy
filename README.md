# ZSnappy

这是google体系中的高速压缩算法:snappy for pascal.

# 起源

最近在弄远程桌面,手贱发到社区,因为桌面同步在编码环节使用了ffmpeg+mjpeg,被一大堆人吐槽.

于是,顺手做了一个图片差分算法.Snappy是这个差分的压缩支持部分.单独剥离以后避免同名,就以ZSnappy命名.

# windows兼容性说明

- 支持objfpc/delphi
- 目前预编译只有x86/x64两个版本,最近有点忙,空下来会给出android/ios/osx各个平台的预编版本
- 预编译的x86/x64需要vs2022依赖库支持

# linux兼容性说明

- 直接安装预编译好的snappy动态库,可以支持arm-v7/arm-arch-64/mips/龙芯,等等版本linux系统
- 我所使用的Linux系统为debian+ubuntu

```
// 安装预编译snappy库
sudo apt-get install libsnappy-dev

// 快速搜索libsnappy.so,只要whereis可以找到,那么ZSnappy就能直接使用
whereis libsnappy.so

// 如果whereis找不到,可能是系统目录错了,直接全盘搜
// 这里注意区分link和母体,直接把母体copy到app目录即可
find / -name libsnappy.so
```

# android兼容性说明

- 暂时无法直接编译出android平台的静态库+动态库
- github被封锁断网,很多依赖项无法get,空了会拉下来编一下

# macos/ios兼容性说明

- mac-mini改装windows,暂时没有可以构建macos/ios的系统工具

# 更新说明

**2024-12** 全部动态库统一使用VS2022构建,依赖库同步更新

 
by.qq600585

2024-4

---

## 技术体系构成

按项目源码文件归类：

- 基础库体系（S01）

## 代码量统计

- 代码行（非空、非注释）：62 行
- 物理行：98 行
- 代码文件：1 个
- 语言构成：Pascal 62 行（100.0%）
- 统计口径：代码行为非空且非注释行，不统计二进制、窗体与工程描述文件。

---

## AI 重生成成本假设估算

> 说明：本仓库代码不一定是全部由 AI 生成，很多可能由人工编写；以下仅为“如果本项目全部代码由 AI 从零重新生成”的假设性估算，不代表实际发生费用。价格按 2026 年 12 月 API 标价（1 美元 ≈ 7.1 元人民币）；假设白天工作（不使用 DeepSeek 夜间空闲折扣），平均失败 1.5 次（1 次成功 + 1.5 次失败重试，共 2.5 次尝试），每轮尝试按源码 token 的输入 5 倍、输出 2 倍计算，不含缓存与 Batch 折扣。

- 源码规模：约 1,422 tokens（按 3.34 字符/token 抽样换算）
- 假设 token 消耗：输入约 17,775 tokens、输出约 7,110 tokens
- DeepSeek（deepseek-v4-pro 白天价）：约 ¥0.35（$0.05）
- Claude（Claude Sonnet 5.5/5.6）：约 ¥0.76（$0.11）
- GPT（GPT-6.2 Sol）：约 ¥0.76（$0.11）
