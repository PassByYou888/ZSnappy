# ZSnappy 

> **Z-series open-source navigation**: this project is part of the Z-series open-source ecosystem. Project entry [zpascal.net/](https://zpascal.net/) · Capability and download overview [zpascal.net](https://zpascal.net/) · Desktop workbench [Z-Studio](https://zpascal.net/zstudio.html) · GitHub [@PassByYou888](https://github.com/PassByYou888) · Feedback [Issues](https://github.com/PassByYou888/ZSnappy/issues)

> Chinese version: [README.md](README.md) | English version: [README_EN.md](README_EN.md)

> **Development philosophy: human-centered, AI-assisted.** All of Lao Zhang's projects follow this principle: without AI, people can still competently take over and continue the existing development. For example, you can take a repository's code and carry on development completely independently of AI, relying on the source code, documentation and standard engineering workflows; AI is a force that accelerates development, not a barrier to taking over a project.

Recently, I was working on remote desktops, and my hands were sent to the community. Because desktop synchronization uses ffmpeg+mjpeg in the coding phase, a lot of people roast about it 
So, I did a simple image differencing algorithm. ZSnappy is the compression support part of this differencing 

# Windows compatibility description 

- Supports objfpc/delphi 
- Currently, only x86/x64 versions are available for pre-compiling. I've been a bit busy lately, but I will provide pre-compiled versions for various platforms such as android/ios/osx when I have free time 
- Precompiled x86/x64 requires vs2017 dependent library support 

# Linux compatibility description 

- Install the pre-compiled snappy dynamic library directly, which supports arm-v7/arm-arch-64/mips/loongson, and other versions of Linux systems 
- The Linux system I use is debian+ubuntu 

``` 
// Install the pre-compiled snappy library 
sudo apt-get install libsnappy-dev 

// Quickly search for libsnappy.so. If it can be found by whereis, ZSnappy can be used directly 
whereis libsnappy.so 

// If whereis cannot find it, it may be because the system directory is incorrect. Search the entire disk directly 
// Here, pay attention to the distinction between link and parent. Simply copy the parent to the app directory 
find / -name libsnappy.so 
``` 

# Android compatibility description 

- Currently unable to directly compile static libraries and dynamic libraries for the Android platform 
- Github is blocked and many dependencies cannot be obtained. I will make a list if it is empty 

# macos/ios compatibility description 

- mac-mini modified for windows, there is currently no system tool available for building macos/ios 
  
by.qq600585 
2024-4

---

## Dependencies

- This repository is a standalone project and declares no mandatory dependency on other repositories in the family; toolchains, third-party components, models and other build/runtime requirements are described in the corresponding sections above.

---

## Technology Systems

Classified by source files:

- Core Library (S01)

---

## Code Statistics

- Code lines (non-empty, non-comment): 62
- Physical lines: 98
- Code files: 1
- Language breakdown: Pascal 62 (100.0%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and, based on statistical estimates, an average of 3 or more failed attempts per project; here we conservatively assume 3 failures (1 success + 3 failed retries = 4 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.
>
> No project is conjured out of thin air: every project is built through repeated failures, setbacks, and retries, which is the normal way an AI agent develops software. Before agents and the AI era became mainstream, the author also frequently overturned his own designs and architectures; each overturn was a step forward, and each overturn meant starting over from scratch. Traces of this evolution can be seen in projects such as ZServer4D and in the path from ZNet to ZNetV2.

- Source size: about 1,422 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 28,440 input tokens, about 11,376 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥0.56 ($0.08)
- Claude (Claude Sonnet 5.5/5.6): about ¥1.21 ($0.17)
- GPT (GPT-6.2 Sol): about ¥1.21 ($0.17)

---

## About the author

**Lao Zhang (QQ: 600585)** — independent developer (PassByYou888), maintaining the Z-family open-source projects. Projects and feedback: <https://github.com/PassByYou888>.
