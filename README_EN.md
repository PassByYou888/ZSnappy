# ZSnappy 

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

## Technology Systems

Classified by source files:

- Core Library (S01)

## Code Statistics

- Code lines (non-empty, non-comment): 62
- Physical lines: 98
- Code files: 1
- Language breakdown: Pascal 62 (100.0%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and an average of 1.5 failed attempts (1 success + 1.5 failed retries = 2.5 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.

- Source size: about 1,422 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 17,775 input tokens, about 7,110 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥0.35 ($0.05)
- Claude (Claude Sonnet 5.5/5.6): about ¥0.76 ($0.11)
- GPT (GPT-6.2 Sol): about ¥0.76 ($0.11)
