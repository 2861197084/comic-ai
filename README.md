# PyComic

<div align=center><img src="https://s1.ax1x.com/2023/04/27/p9QYxmj.png"></div>

## APP 介绍

基于人工智能的图片动漫化，组成：GUI 界面（PySide6 实现电脑端 APP）+ 内容主体（Python 实现 AI 功能），GUI 模板是 [PyDracula](https://github.com/Wanderson-Magalhaes/Modern_GUI_PyDracula_PySide6_or_PyQt6)，AI 模型是 [AnimeGANv2](https://github.com/TachibanaYoshino/AnimeGANv2) 

主要功能：

1. 选择合适模型，图片动漫化
2. 系统监控，查看电脑信息（如显卡信息、CUDA 版本等）

#### 部分软件截图

<div align=center><img src="https://s1.ax1x.com/2023/04/27/p9Qt9kq.png"></div>

<div align=center><img src="https://s1.ax1x.com/2023/04/27/p9QtFpT.png"></div>

<div align=center><img src="https://s1.ax1x.com/2023/04/27/p9Qtk1U.png"></div>

## 运行项目

1. 需要调整 `comic.bat` 中的参数

2. 如果没有 `torch` 或者 `tensorflow` 库，需要注释 `infomation.py` 中的如下引用头

```python
# import torch
# import tensorflow as tf
```

3. **先运行 `infomation.py` 再运行 `main.py`**
