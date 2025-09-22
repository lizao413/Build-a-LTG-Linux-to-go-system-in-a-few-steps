# Download necessary softwares
## 1. Vmware
## 2. Ubuntu iso file
# Complete installations
## 1.
# Adjustments
## 1. Switch repo to Tsinghua University[https://mirrors.tuna.tsinghua.edu.cn/help/ubuntu/]
### Don't forget to backup.(mv ubuntu.sources ubuntu.sources.bak)
## 2. Add Chinese input method
### sudo apt install ibus
### sudo apt install ibus-pinyin
### ibus restart
### Then turn to the Settings - Keyboard - Input resources - Add input resources.
## 3. Solve the problem of time confliction.
### sudo timedatectl set-local-rtc 1
