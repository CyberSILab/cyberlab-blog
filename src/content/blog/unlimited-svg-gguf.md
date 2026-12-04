---
title: '4GB 显存就能跑！Unlimited-SVG 本地部署教程｜图片重绘成可编辑 SVG，Q4_K_M 只要 1.95GB'
pubDate: 2026-12-02
tags: ['本地部署', 'SVG', 'llamacpp', '量化']
cover:
  lines: ['Unlimited-SVG', '图片 → SVG']
  image: 'https://pub-91f72e336e484acc9cc9544023ba0139.r2.dev/2026/12/41c019878421140daa02f7fdfb5eee05.webp'
  cls: c5
  sub: '4GB 显存 · 本地运行'
---
大家好，这里是赛博实验室。今天分享百度 **Unlimited-SVG** 的 Windows 本地部署。给它一张图，它会重画成一份 SVG，浏览器和 Inkscape 都能打开、也能改。

这期用 Xylolabs 的 量化GGUF模型，默认 **Q4_K_M**：文本 **1.95GB**，视觉塔 **868MB**，**4GB 显存就能跑**，CPU跑速度也不慢。

## 模型简介

- **来源**：百度开源，Xylolabs 转成 GGUF
- **任务**：一张图进，一段 SVG 出
- **体量**：每 token 大约只算 0.5B，上下文 32K
- **输入**： 2048×2048 的灰底
- **协议**：MIT

## 测试环境


| 项目   | 配置                                  |
| ---- | ----------------------------------- |
| 操作系统 | Windows 11 64-bit 家庭版               |
| 显卡   | NVIDIA RTX 2000 Ada Laptop GPU（8GB） |
| 处理器  | 13th Gen Intel Core i7-13700H       |
| 内存   | 32GB DDR5 5600MHz                   |
| 存储   | NVMe SSD，预留 20GB 以上                 |


4GB 显存用 Q4_K_M 就能跑。路径不要带中文，下面都放在 `D:\AI\unlimited-svg`。

## 资源下载

- **夸克网盘打包**：https://pan.quark.cn/s/0281e7a7fe5e

## 一、下载模型

- Hugging Face：[Xylolabs/Unlimited-SVG-GGUF](https://huggingface.co/Xylolabs/Unlimited-SVG-GGUF/tree/main)
- 国内镜像：[hf-mirror.com/Xylolabs/Unlimited-SVG-GGUF](https://hf-mirror.com/Xylolabs/Unlimited-SVG-GGUF/tree/main)


| 文件                               | 大小     | 说明         |
| -------------------------------- | ------: | ---------- |
| `Unlimited-SVG-Q4_K_M.gguf`      | 1.95GB | 文本模型，默认用这档 |
| `mmproj-Unlimited-SVG-BF16.gguf` | 868MB  | 视觉塔，必下     |
| `llama.cpp-unlimited-svg.patch`  | 14KB   | 补丁，必下      |


这三个文件放进 `D:\AI\unlimited-svg`。

## 二、编译 llama.cpp

先装好 [Git](https://git-scm.com/download/win)、[CMake](https://cmake.org/download/)、Visual Studio 2022 的「使用 C++ 的桌面开发」，N 卡再装 CUDA Toolkit。

```powershell
cd D:\AI
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
git checkout ce94c097bc2e6d8023728ce9f85de8247264d8b7
git apply D:\AI\unlimited-svg\llama.cpp-unlimited-svg.patch
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j --target llama-mtmd-cli
```

编完用这个：

```text
D:\AI\llama.cpp\build\bin\Release\llama-mtmd-cli.exe
```

没打补丁会报 `unknown projector type: unlimitedsvg`。

## 三、处理图片

图片要先铺白底，再垫成 2048×2048 的灰色方图。透明的地方不处理，会变成黑块。

```powershell
python -m pip install pillow
```

把下面存成 `D:\AI\unlimited-svg\prep.py`：

```python
import sys
from PIL import Image, ImageOps

image = ImageOps.exif_transpose(Image.open(sys.argv[1])).convert("RGBA")
white = Image.new("RGB", image.size, (255, 255, 255))
white.paste(image, mask=image.getchannel("A"))
ImageOps.pad(
    white, (2048, 2048), method=Image.Resampling.BICUBIC, color=(127, 127, 127)
).save("input-2048.png")
```

```powershell
cd D:\AI\unlimited-svg
python prep.py D:\images\your.png
```

## 四、生成 SVG

提示词是  `SVG:`，前面有一个空格，不要自己再加别的字。

```powershell
cd D:\AI\llama.cpp\build\bin\Release
.\llama-mtmd-cli.exe `
  -m D:\AI\unlimited-svg\Unlimited-SVG-Q4_K_M.gguf `
  --mmproj D:\AI\unlimited-svg\mmproj-Unlimited-SVG-BF16.gguf `
  --image D:\AI\unlimited-svg\input-2048.png `
  -p " SVG:" `
  --chat-template deepseek-ocr `
  --temp 0 -n 30000 -c 32768 `
  --flash-attn off -ngl 99 |
  Out-File -Encoding utf8 D:\AI\unlimited-svg\output.svg
```

图标、流程图、表格保持 `--temp 0`。照片改成 `--temp 0.6`，不然笔画容易重复。

用浏览器打开 `output.svg`。开头如果不是 `<svg`，从 `<svg` 裁到 `</svg>` 就行。

## 五、想要更清晰

默认就用 Q4_K_M，4GB 显存够用。视觉塔不用换，只换文本模型：


| 文件                          | 大小     | 什么时候用      |
| --------------------------- | ------: | ---------- |
| `Unlimited-SVG-Q4_K_M.gguf` | 1.95GB | 默认，4GB 显存  |
| `Unlimited-SVG-IQ4_XS.gguf` | 1.64GB | 还要再小一点     |
| `Unlimited-SVG-Q5_K_M.gguf` | 2.22GB | 某张图写不完整时再换 |
| `Unlimited-SVG-Q6_K.gguf`   | 2.61GB | 更清晰        |
| `Unlimited-SVG-Q8_0.gguf`   | 3.13GB | 更贴近原版      |


## 效果参考

这是百度放出的官方样例：

![Unlimited-SVG 官方样例：把画面重绘成 SVG](https://github.com/baidu/Unlimited-SVG/raw/main/assets/unlimited-svg-case-studies.gif)

在线试可以看 [Hugging Face Space](https://huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU)。



博主实测：

1. 参考图

![LOGO](https://pub-91f72e336e484acc9cc9544023ba0139.r2.dev/2026/12/deee81ff45e169dafa80857768dd4a4e.png)

​		svg结果：

<svg xmlns="http://www.w3.org/2000/svg" width="1024" height="1024" viewBox="0 0 1024 1024">
  <g id="fig1-background">
    <path fill="#f8f6ef" d="M0 0H1024V1024H0Z"/>
  </g>
  <g id="fig1-circular-frame">
    <path fill="#1b384d" d="M862 512A350 350 0 1 1 162 512 350 350 0 1 1 862 512Z"/>
  </g>
  <g id="fig1-inner-border">
    <path fill="#f8f6ef" d="M830 512A318 318 0 1 1 194 512 318 318 0 1 1 830 512Z"/>
  </g>
  <g id="fig1-sky">
    <path fill="#1b384d" d="M799 512A287 287 0 1 1 225 512 287 287 0 1 1 799 512Z"/>
  </g>
  <g id="fig1-sun">
    <path fill="#f6b747" d="M722 375A75 75 0 1 1 573 375 75 75 0 1 1 722 375Z"/>
  </g>
  <g id="fig1-mountain-peaks">
    <path fill="#f8f6ef" d="M280 626 459 344 552 483 608 414 744 626Z"/>
    <path fill="#318988" d="M280 626 552 483 608 414 744 626Z"/>
  </g>
  <g id="fig1-mountain-facets">
    <path fill="#48aaa3" d="M280 626 423 474 458 405 514 468 552 483 589 626Z"/>
  </g>
  <g id="fig1-water-ripples" fill="#f8f6ef">
    <path d="M324 656C355 638 385 638 416 654 450 673 473 673 507 656 540 638 570 638 602 654 635 673 659 673 691 657 696 654 702 656 704 661 706 666 703 671 699 673 663 692 632 692 594 671 566 656 542 656 514 671 477 692 446 692 409 671 381 656 358 656 334 673 329 676 323 674 320 670 318 665 319 659 324 656Z"/>
    <path d="M378 703C410 686 440 687 471 703 503 719 526 719 558 703 589 687 619 687 644 703 649 706 651 711 648 716 646 721 640 722 635 719 614 707 592 706 566 719 530 737 499 737 463 719 437 706 414 707 388 720 383 723 377 721 374 716 372 711 374 706 378 703Z"/>
  </g>
</svg>

2. 参考图

![](https://pub-91f72e336e484acc9cc9544023ba0139.r2.dev/2026/12/ffb8f17394f88da479d93642f5a011fa.png)

​         svg 结果：

<svg xmlns="http://www.w3.org/2000/svg" width="1024" height="1024" viewBox="0 0 1024 1024">
  <defs>
    <rect id="fig2-metric-bar" width="47" height="116" rx="5" y="170"/>
    <rect id="fig2-legend-marker" width="14" height="15" rx="3" y="170"/>
  </defs>
  <g id="fig2-background">
    <rect width="1024" height="683" fill="#eaf0f6" y="170"/>
    <rect width="1024" height="71" fill="#152f49" y="170"/>
  </g>
  <g id="fig2-header" font-family="Arial, Helvetica, sans-serif" font-size="14">
    <text x="33" y="218" fill="#ffffff" font-size="26" font-weight="700" letter-spacing="1">NORTHSTAR / SALES REPORT</text>
    <text x="998" y="215" text-anchor="end" fill="#e7ecf2" font-size="17" letter-spacing="1">FY 2026 • Q3</text>
  </g>
  <g id="fig2-revenue-card" font-size="14">
    <rect x="30" y="266" width="308" height="105" rx="13" fill="#ffffff"/>
    <g font-family="Arial, Helvetica, sans-serif">
      <text x="49" y="292" fill="#62788d" font-size="18" letter-spacing="1">Revenue</text>
      <text x="49" y="332" fill="#152f49" font-size="33" font-weight="700" letter-spacing="1">$128,400</text>
      <text x="249" y="346" fill="#2c8f77" font-size="18" font-weight="700">+12.5%</text>
    </g>
  </g>
  <g id="fig2-order-card" font-size="14">
    <rect x="358" y="266" width="312" height="105" rx="13" fill="#ffffff"/>
    <g font-family="Arial, Helvetica, sans-serif">
      <text x="377" y="292" fill="#62788d" font-size="18" letter-spacing="1">Orders</text>
      <text x="377" y="331" fill="#152f49" font-size="33" font-weight="700" letter-spacing="1">1,284</text>
      <text x="589" y="346" fill="#2c8f77" font-size="18" font-weight="700">+8.2%</text>
    </g>
  </g>
  <g id="fig2-margin-card" font-size="14">
    <rect x="687" y="259" width="306" height="110" rx="13" fill="#ffffff"/>
    <g font-family="Arial, Helvetica, sans-serif">
      <text x="706" y="292" fill="#62788d" font-size="18" letter-spacing="1">Margin</text>
      <text x="706" y="331" fill="#152f49" font-size="33" font-weight="700" letter-spacing="1">24.6%</text>
      <text x="911" y="346" fill="#c65046" font-size="18" font-weight="700">-1.4 pp</text>
    </g>
  </g>
  <g id="fig2-monthly-revenue-chart" font-size="14">
    <rect x="30" y="392" width="600" height="414" rx="14" fill="#ffffff"/>
    <g id="fig2-chart-heading" font-family="Arial, Helvetica, sans-serif">
      <text x="49" y="428" fill="#152f49" font-size="26" font-weight="700" letter-spacing="1">Monthly revenue</text>
      <text x="49" y="452" fill="#62788d" font-size="16" letter-spacing="1">USD thousands</text>
    </g>
    <g id="fig2-chart-grid" fill="none" stroke="#e1e7ed" stroke-width="1">
      <path d="M94 496H597"/>
      <path d="M94 542H597"/>
      <path d="M94 590H597"/>
      <path d="M94 638H597"/>
      <path d="M94 685H597"/>
      <path d="M94 732H597"/>
    </g>
    <g id="fig2-chart-grid-heading" font-family="Arial, Helvetica, sans-serif" font-size="16" fill="#62788d" text-anchor="end">
      <text x="81" y="501">50</text>
      <text x="81" y="547">40</text>
      <text x="81" y="595">30</text>
      <text x="81" y="643">20</text>
      <text x="81" y="690">10</text>
      <text x="81" y="737">0</text>
    </g>
    <g id="fig2-revenue-bars">
      <g fill="#328fa0">
        <use href="#fig2-metric-bar" x="110" y="453"/>
        <use href="#fig2-metric-bar" x="189" y="414"/>
        <use href="#fig2-metric-bar" x="269" y="429"/>
        <use href="#fig2-metric-bar" x="348" y="391"/>
        <use href="#fig2-metric-bar" x="428" y="362"/>
      </g>
      <use href="#fig2-metric-bar" x="507" y="335" fill="#e9a148"/>
    </g>
    <g id="fig2-bar-value-labels" font-family="Arial, Helvetica, sans-serif" font-size="16" font-weight="700" text-anchor="middle" fill="#152f49">
      <text x="132" y="615">23</text>
      <text x="211" y="578">31</text>
      <text x="291" y="592">28</text>
      <text x="370" y="554">36</text>
      <text x="450" y="526">42</text>
      <text x="529" y="498">48</text>
    </g>
    <g id="fig2-month-labels" font-family="Arial, Helvetica, sans-serif" font-size="16" letter-spacing="1" fill="#62788d" text-anchor="middle">
      <text x="132" y="753">Apr</text>
      <text x="211" y="753">May</text>
      <text x="291" y="753">Jun</text>
      <text x="370" y="753">Jul</text>
      <text x="450" y="753">Aug</text>
      <text x="529" y="753">Sep</text>
    </g>
  </g>
  <g id="fig2-sales-chart" font-size="14">
    <rect x="649" y="392" width="344" height="412" rx="14" fill="#ffffff"/>
    <g font-family="Arial, Helvetica, sans-serif">
      <text x="670" y="428" fill="#152f49" font-size="26" font-weight="700" letter-spacing="1">Sales by channel</text>
      <g fill="#152f49" font-size="33" font-weight="700" letter-spacing="1" text-anchor="middle">
        <text x="822" y="556">100%</text>
        <text x="945" y="689" font-size="18">50%</text>
        <text x="945" y="727" font-size="18">30%</text>
        <text x="948" y="765" font-size="18">20%</text>
      </g>
      <text x="822" y="582" text-anchor="middle" font-size="16" fill="#62788d" letter-spacing="1">All sales</text>
    </g>
    <g id="fig2-donut-chart">
      <path d="M822 506A74 74 0 1 1 822 663 94 94 0 0 0 822 506ZM822 538A52 52 0 1 0 822 630 52 52 0 0 0 822 538Z" fill="#328fa0" fill-rule="evenodd"/>
      <path d="M718 525A105 105 0 0 1 822 450L822 486A70 70 0 0 0 753 537Z" fill="#4e6b9b"/>
      <path d="M718 525 753 537A70 70 0 0 0 822 630L822 668A105 105 0 0 1 718 525Z" fill="#e9a148"/>
    </g>
    <g id="fig2-legend" font-family="Arial, Helvetica, sans-serif" font-size="18" fill="#152f49">
      <use href="#fig2-legend-marker" x="674" y="505" fill="#328fa0"/>
      <use href="#fig2-legend-marker" x="674" y="542" fill="#e9a148"/>
      <use href="#fig2-legend-marker" x="674" y="580" fill="#4e6b9b"/>
      <text x="703" y="689">Online</text>
      <text x="703" y="727">Retail</text>
      <text x="703" y="765">Partners</text>
    </g>
  </g>
  <g id="fig2-footer" font-family="Arial, Helvetica, sans-serif" font-size="14">
    <text x="31" y="833" fill="#62788d" font-size="14" letter-spacing="1">Data through 30 Sep 2026 | Internal reporting</text>
  </g>
</svg>

3. 参考图

​	![](https://pub-91f72e336e484acc9cc9544023ba0139.r2.dev/2026/12/677f14223e27272abd1a002069cf7b12.png)

​	生成svg：

<svg xmlns="http://www.w3.org/2000/svg" width="1024" height="658" viewBox="0 183 1024 658">
  <defs>
    <linearGradient id="fig3-sky" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#f9c58f"/>
      <stop offset="1" stop-color="#fbd09b"/>
    </linearGradient>
    <linearGradient id="fig3-water" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#79a5a5"/>
      <stop offset="0.55" stop-color="#54818e"/>
      <stop offset="1" stop-color="#3d6578"/>
    </linearGradient>
    <linearGradient id="fig3-sun" x1="0" y1="0" x2="0" y2="1">
      <stop stop-color="#ffedb9"/>
      <stop offset="1" stop-color="#f9e6b0"/>
    </linearGradient>
    <g id="fig3-window">
      <rect width="11" height="16" rx="1" fill="#f8d58e" y="183"/>
      <path d="M5 184V198" fill="none" stroke="#f4d49a" stroke-width="1"/>
      <path d="M1 184V198" fill="none" stroke="#e9c17e" stroke-width="1"/>
    </g>
    <g id="fig3-darkWindow">
      <rect width="11" height="16" rx="1" fill="#4d6d73" y="183"/>
      <path d="M5 184V198" fill="none" stroke="#3e5b63" stroke-width="1"/>
      <path d="M1 184V198" fill="none" stroke="#6c8585" stroke-width="1"/>
    </g>
    <g id="fig3-blueWindow">
      <rect width="11" height="16" rx="1" fill="#4b6b73" y="183"/>
      <path d="M5 184V198" fill="none" stroke="#3e5b64" stroke-width="1"/>
      <path d="M1 184V198" fill="none" stroke="#6c8585" stroke-width="1"/>
    </g>
    <g id="fig3-goldWindow">
      <rect width="11" height="16" rx="1" fill="#f8d58e" y="183"/>
      <path d="M5 184V198" fill="none" stroke="#f3d49a" stroke-width="1"/>
      <path d="M1 184V198" fill="none" stroke="#e9c17e" stroke-width="1"/>
    </g>
    <g id="fig3-row4">
      <use href="#fig3-window"/>
      <use href="#fig3-darkWindow" x="19"/>
      <use href="#fig3-window" x="38"/>
      <use href="#fig3-darkWindow" x="57"/>
    </g>
    <g id="fig3-row5">
      <use href="#fig3-darkWindow"/>
      <use href="#fig3-darkWindow" x="19"/>
      <use href="#fig3-window" x="38"/>
      <use href="#fig3-darkWindow" x="57"/>
    </g>
    <g id="fig3-row6">
      <use href="#fig3-darkWindow"/>
      <use href="#fig3-darkWindow" x="19"/>
      <use href="#fig3-window" x="38"/>
      <use href="#fig3-darkWindow" x="57"/>
    </g>
    <g id="fig3-row7">
      <use href="#fig3-window"/>
      <use href="#fig3-darkWindow" x="19"/>
      <use href="#fig3-window" x="38"/>
      <use href="#fig3-darkWindow" x="57"/>
    </g>
    <g id="fig3-row8">
      <use href="#fig3-window"/>
      <use href="#fig3-darkWindow" x="19"/>
      <use href="#fig3-window" x="38"/>
      <use href="#fig3-darkWindow" x="57"/>
    </g>
    <g id="fig3-row9">
      <use href="#fig3-window"/>
      <use href="#fig3-darkWindow" x="19"/>
      <use href="#fig3-window" x="38"/>
      <use href="#fig3-darkWindow" x="57"/>
    </g>
    <g id="fig3-row10">
      <use href="#fig3-window"/>
      <use href="#fig3-darkWindow" x="19"/>
      <use href="#fig3-window" x="38"/>
      <use href="#fig3-darkWindow" x="57"/>
    </g>
    <g id="fig3-ripple" fill="none" stroke="#c4c5a5" stroke-width="1" opacity="0.48">
      <path d="M0 183H41M49 183H61"/>
    </g>
  </defs>
  <g id="fig3-background">
    <path fill="url(#fig3-sky)" d="M0 183H1024V841H0Z"/>
    <circle cx="804" cy="315" r="74" fill="url(#fig3-sun)"/>
    <path fill="#fff0c9" opacity="0.8" d="M73 291C75 281 87 274 101 278 107 265 119 263 134 271 149 265 162 273 169 285 183 279 197 283 206 291Z"/>
    <path fill="#fff0d0" opacity="0.8" d="M365 311C367 303 375 299 385 302 389 292 399 291 408 297 419 293 429 299 433 307 443 302 453 305 459 311Z"/>
    <path fill="#fff0d0" opacity="0.8" d="M680 260C681 253 689 249 697 252 701 243 709 243 715 248 725 244 734 249 738 256 747 252 755 255 760 260Z"/>
    <g fill="none" stroke="#6b7e7b" stroke-width="2" stroke-linecap="round">
      <path d="M227 273Q237 264 247 273 256 265 265 273"/>
      <path d="M182 298Q193 289 203 298 212 290 221 298"/>
      <path d="M256 316Q266 307 275 316 285 307 295 316"/>
      <path d="M622 265Q632 255 642 265 651 256 660 265"/>
    </g>
  </g>
  <g id="fig3-distant-mountains">
    <path fill="#8ca69d" d="M0 491 131 347 241 435 361 322 429 389 571 358 621 399 834 369 926 421 1024 491V607H0Z"/>
    <path fill="#7e9e96" d="M0 509 131 347 241 435 311 395 361 322 429 389 571 358 621 399 834 369 926 421 1024 491V607H0Z"/>
    <path fill="#6e9690" d="M0 509 31 495 31 607H0Z"/>
  </g>
  <g id="fig3-city-buildings">
    <g id="fig3-left-low-building">
      <path fill="#c77e5d" d="M27 471H108V607H27Z"/>
      <path fill="#8e5148" d="M21 471 66 436 110 471Z"/>
      <use href="#fig3-row9" x="38" y="310"/>
      <use href="#fig3-row8" x="38" y="337"/>
      <use href="#fig3-row7" x="38" y="364"/>
      <use href="#fig3-row6" x="38" y="391"/>
      <path fill="#a15f4c" d="M56 589H76V607H56Z"/>
    </g>
    <g id="fig3-left-tall-building">
      <path fill="#d9a66e" d="M109 431H180V607H109Z"/>
      <path fill="#b77e58" d="M180 431 193 442V607H180Z"/>
      <path fill="#6c6b60" d="M106 423H182V432H106Z"/>
      <use href="#fig3-row9" x="119" y="270"/>
      <use href="#fig3-row8" x="119" y="297"/>
      <use href="#fig3-row7" x="119" y="324"/>
      <use href="#fig3-row6" x="119" y="351"/>
      <use href="#fig3-row5" x="119" y="378"/>
      <use href="#fig3-row4" x="119" y="405"/>
      <path fill="#b17b55" d="M135 591H155V607H135Z"/>
      <path fill="#c18b5e" d="M141 585H150V591H141Z"/>
    </g>
    <g id="fig3-left-middle-building">
      <path fill="#b9b18b" d="M193 465H257V607H193Z"/>
      <path fill="#b5a17b" d="M193 465H257V481H193Z"/>
      <path fill="#f4dba0" d="M182 481H267V607H182Z"/>
      <path fill="#f8e4b0" d="M181 479H268V484H181Z"/>
      <use href="#fig3-row9" x="195" y="321"/>
      <use href="#fig3-row8" x="195" y="348"/>
      <use href="#fig3-row7" x="195" y="375"/>
      <use href="#fig3-row6" x="195" y="402"/>
      <path fill="#8b8b73" d="M215 591H235V607H215Z"/>
    </g>
    <g id="fig3-left-center-building">
      <path fill="#7e9e96" d="M271 397H355V607H271Z"/>
      <path fill="#5e8b85" d="M355 397 368 408V607H355Z"/>
      <path fill="#8c5149" d="M265 397 313 362 360 397Z"/>
      <use href="#fig3-row9" x="280" y="237"/>
      <use href="#fig3-row8" x="280" y="264"/>
      <use href="#fig3-row7" x="280" y="291"/>
      <use href="#fig3-row5" x="280" y="318"/>
      <use href="#fig3-row4" x="280" y="345"/>
      <use href="#fig3-row3" x="280" y="372"/>
      <use href="#fig3-row2" x="280" y="399"/>
      <path fill="#4e7b7b" d="M303 591H323V607H303Z"/>
    </g>
    <g id="fig3-center-left-building">
      <path fill="#b8c5a8" d="M360 451H424V607H360Z"/>
      <path fill="#5e8b85" d="M424 451 433 459V607H424Z"/>
      <path fill="#6c6b60" d="M358 444H425V453H358Z"/>
      <use href="#fig3-row9" x="371" y="292"/>
      <use href="#fig3-row8" x="371" y="319"/>
      <use href="#fig3-row7" x="371" y="346"/>
      <use href="#fig3-row5" x="371" y="373"/>
      <use href="#fig3-row4" x="371" y="400"/>
      <path fill="#8b8b73" d="M383 591H401V607H383Z"/>
    </g>
    <g id="fig3-central-tower">
      <path fill="#c17e62" d="M427 369H521V607H427Z"/>
      <path fill="#a56651" d="M521 369 534 378V607H521Z"/>
      <path fill="#f8dda4" d="M424 365H523V370H424Z"/>
      <path fill="#a56651" d="M436 350H512V365H436Z"/>
      <use href="#fig3-row9" x="437" y="207"/>
      <use href="#fig3-row8" x="437" y="234"/>
      <use href="#fig3-row7" x="437" y="261"/>
      <use href="#fig3-row5" x="437" y="288"/>
      <use href="#fig3-row4" x="437" y="315"/>
      <use href="#fig3-row3" x="437" y="342"/>
      <use href="#fig3-row2" x="437" y="369"/>
      <use href="#fig3-row1" x="437" y="396"/>
      <path fill="#a15f4c" d="M464 589H483V607H464Z"/>
    </g>
    <g id="fig3-middle-right-building">
      <path fill="#c77e5e" d="M523 439H593V607H523Z"/>
      <path fill="#a05d4d" d="M593 439 601 447V607H593Z"/>
      <path fill="#8c5149" d="M521 439 558 402 597 439Z"/>
      <use href="#fig3-row9" x="536" y="278"/>
      <use href="#fig3-row8" x="536" y="305"/>
      <use href="#fig3-row7" x="536" y="332"/>
      <use href="#fig3-row5" x="536" y="359"/>
      <use href="#fig3-row4" x="536" y="386"/>
      <use href="#fig3-row2" x="536" y="413"/>
      <path fill="#a15f4c" d="M549 589H569V607H549Z"/>
      <path fill="#b16d54" d="M553 585H563V589H553Z"/>
    </g>
    <g id="fig3-right-center-building">
      <path fill="#e0b47b" d="M597 405H686V607H597Z"/>
      <path fill="#b9845e" d="M686 405 700 415V607H686Z"/>
      <path fill="#6c6b60" d="M593 397H689V406H593Z"/>
      <use href="#fig3-row9" x="607" y="245"/>
      <use href="#fig3-row8" x="607" y="272"/>
      <use href="#fig3-row7" x="607" y="299"/>
      <use href="#fig3-row5" x="607" y="326"/>
      <use href="#fig3-row4" x="607" y="353"/>
      <use href="#fig3-row3" x="607" y="380"/>
      <use href="#fig3-row2" x="607" y="407"/>
      <path fill="#f8dba0" d="M631 589H651V607H631Z"/>
    </g>
    <g id="fig3-far-right-building">
      <path fill="#b9c5a7" d="M759 437H850V607H759Z"/>
      <path fill="#5e8b85" d="M850 437 862 447V607H850Z"/>
      <path fill="#8c5149" d="M754 434 804 398 853 434Z"/>
      <use href="#fig3-row9" x="770" y="275"/>
      <use href="#fig3-row8" x="770" y="302"/>
      <use href="#fig3-row7" x="770" y="329"/>
      <use href="#fig3-row5" x="770" y="356"/>
      <use href="#fig3-row4" x="770" y="383"/>
      <use href="#fig3-row3" x="770" y="410"/>
      <path fill="#8c8b73" d="M792 589H812V607H792Z"/>
    </g>
    <g id="fig3-right-low-building">
      <path fill="#b9c5a7" d="M853 471H922V607H853Z"/>
      <path fill="#5e8b85" d="M922 471 930 479V607H922Z"/>
      <path fill="#6c6b60" d="M850 463H924V472H850Z"/>
      <use href="#fig3-row9" x="865" y="312"/>
      <use href="#fig3-row8" x="865" y="339"/>
      <use href="#fig3-row7" x="865" y="366"/>
      <use href="#fig3-row5" x="865" y="393"/>
      <path fill="#8c8b73" d="M879 591H897V607H879Z"/>
    </g>
    <g id="fig3-far-right-tower">
      <path fill="#c17e62" d="M926 421H1011V607H926Z"/>
      <path fill="#a05f4d" d="M1011 421 1023 430V607H1011Z"/>
      <path fill="#f8dda4" d="M923 417H1013V422H923Z"/>
      <path fill="#a05f4d" d="M935 402H1001V417H935Z"/>
      <use href="#fig3-row9" x="937" y="260"/>
      <use href="#fig3-row8" x="937" y="287"/>
      <use href="#fig3-row7" x="937" y="314"/>
      <use href="#fig3-row5" x="937" y="341"/>
      <use href="#fig3-row4" x="937" y="368"/>
      <use href="#fig3-row2" x="937" y="395"/>
      <path fill="#a15f4c" d="M959 589H978V607H959Z"/>
    </g>
  </g>
  <g id="fig3-water-layer">
    <path fill="url(#fig3-water)" d="M0 607H1024V841H0Z"/>
    <path fill="#d8c49b" d="M0 606H1024V617H0Z"/>
    <g fill="none" stroke="#c4c5a5" stroke-width="1" opacity="0.48">
      <path d="M877 631H902M850 651H897M897 655H940M955 655H1001M962 674H1011"/>
      <path d="M635 655H660M707 675H721M775 681H788"/>
      <path d="M193 671H243M245 673H295M20 716H47M113 735H136"/>
      <path d="M442 714H487M379 724H438M551 724H607M553 737H613"/>
      <path d="M36 747H74M473 754H537M511 751H557M633 753H657M673 747H721"/>
      <path d="M733 734H775M717 754H739M744 762H763M899 769H930"/>
      <path d="M299 799H337M233 820H295M247 824H295M299 828H351"/>
      <path d="M579 812H641M611 825H651M667 805H700M745 797H789M745 821H779M817 825H863"/>
    </g>
    <g fill="none" stroke="#a8b9a5" stroke-width="1" opacity="0.35">
      <path d="M0 711H19M179 712H197M379 722H438M567 699H585M583 705H600"/>
      <path d="M567 774H619M557 790H623M601 825H651M673 805H700"/>
      <path d="M740 797H789M745 821H779M817 825H863"/>
    </g>
  </g>
  <g id="fig3-bridge">
    <path fill="#7e5b55" d="M0 637H435L581 685V695L0 649Z"/>
    <path fill="#c18a68" d="M0 629H435L581 677V685L435 639H0Z"/>
    <path fill="#d4a17a" d="M0 629H435L581 677V681L435 635H0Z"/>
    <g fill="#a16f58">
      <path d="M27 631H36V695H27Z"/>
      <path d="M95 631H105V695H95Z"/>
      <path d="M165 631H175V695H165Z"/>
      <path d="M235 631H244V695H235Z"/>
      <path d="M304 631H313V695H304Z"/>
      <path d="M373 631H383V695H373Z"/>
    </g>
    <g fill="#8b6253">
      <path d="M20 694H41V703H20Z"/>
      <path d="M89 694H111V703H89Z"/>
      <path d="M159 694H180V703H159Z"/>
      <path d="M228 694H249V703H228Z"/>
      <path d="M298 694H319V703H298Z"/>
      <path d="M367 694H389V703H367Z"/>
    </g>
    <g fill="none" stroke="#6c6b60" stroke-width="3">
      <path d="M0 617H435L581 665"/>
      <path d="M11 617V633M33 617V633M55 617V633M77 617V633M99 617V633M121 617V633M143 617V633M165 617V633M187 617V633M209 617V633M231 617V633M253 617V633M275 617V633M297 617V633M319 617V633M341 617V633M363 617V633M385 617V633M407 617V633M429 617V633M457 625V639M479 633V647M501 640V655M523 648V662M545 655V670M567 663V677"/>
    </g>
  </g>
  <g id="fig3-sailboats">
    <g id="fig3-left-sailboat">
      <path d="M287 769 323 713 355 769Z" fill="#f8e6b9"/>
      <path d="M323 713 355 769H323Z" fill="#e8bd7e"/>
      <path d="M323 713 355 769H323Z" fill="#e8bd7e"/>
      <path d="M323 711V773" fill="none" stroke="#4e6b6b" stroke-width="3"/>
      <path d="M323 713 355 769H323Z" fill="#e8bd7e"/>
      <path d="M323 713 355 769H323Z" fill="#e8bd7e"/>
      <path d="M323 713 355 769H323Z" fill="#e8bd7e"/>
      <path d="M323 713 355 769H323Z" fill="#e8bd7e"/>
      <path d="M279 773H367L353 785H293Z" fill="#a34f43"/>
      <path d="M323 713 355 769" fill="none" stroke="#4e6b6b" stroke-width="2"/>
    </g>
    <g id="fig3-right-sailboat">
      <path d="M637 697 680 627 721 697Z" fill="#f8e6b9"/>
      <path d="M680 627 721 697H680Z" fill="#e8bd7e"/>
      <path d="M680 627 721 697H680Z" fill="#e8bd7e"/>
      <path d="M681 625V703" fill="none" stroke="#4e6b6b" stroke-width="3"/>
      <path d="M681 627 721 697H681Z" fill="#e8bd7e"/>
      <path d="M681 627 721 697H681Z" fill="#e8bd7e"/>
      <path d="M627 703H737L721 717H643Z" fill="#a34f43"/>
      <path d="M681 627 721 697" fill="none" stroke="#4e6b6b" stroke-width="2"/>
      <path d="M681 625 701 629 681 633Z" fill="#c45e43"/>
    </g>
    <g id="fig3-foreground-sailboat">
      <path d="M778 754 833 663 887 754Z" fill="#f8e6b9"/>
      <path d="M833 663 887 754H833Z" fill="#e8bd7e"/>
      <path d="M833 663 887 754H833Z" fill="#e8bd7e"/>
      <path d="M835 661V761" fill="none" stroke="#4e6b6b" stroke-width="3"/>
      <path d="M835 663 861 667 835 673Z" fill="#c65e43"/>
    </g>
  </g>
  <g id="fig3-foreground-shore">
    <path fill="#204f53" d="M0 841V785C27 762 61 759 95 767 143 777 185 805 219 841Z"/>
    <path fill="#e4c17b" d="M0 785C19 767 45 769 63 769 89 763 111 773 121 791 129 805 129 817 121 825L105 841H0Z"/>
    <path fill="#2c5b50" d="M0 841V817C11 821 23 815 31 805 37 795 41 783 53 777 67 769 83 773 95 779 111 787 119 801 119 815 119 821 115 825 111 829 123 827 131 831 131 841Z"/>
    <path fill="#e4c17b" d="M0 763C11 751 27 753 37 763 47 773 49 787 41 799 35 809 23 813 13 817 9 819 4 819 0 817Z"/>
    <path fill="#e4c17b" d="M47 779C57 771 71 773 79 781 87 789 87 801 81 811 75 821 63 825 53 821 41 817 35 807 37 797 38 789 41 783 47 779Z"/>
    <path fill="#e4c17b" d="M47 807C57 801 69 805 75 815 81 825 75 835 65 839 55 842 45 837 43 827 41 819 43 812 47 807Z"/>
    <circle cx="84" cy="767" r="14" fill="#5c8460"/>
    <circle cx="77" cy="809" r="15" fill="#3e6c59"/>
    <path fill="#e4c17b" d="M93 827 103 825 101 829Z"/>
    <path fill="#204f53" d="M853 841C877 811 907 791 941 779 969 769 999 771 1024 783V841Z"/>
    <path fill="#3e6b5b" d="M911 799C911 785 921 773 933 771 931 759 943 747 955 748 963 748 969 752 974 757 981 743 993 737 1005 739 1013 740 1020 745 1024 751V817C1017 827 1005 833 993 831 985 830 979 827 974 821 965 829 953 832 941 829 923 827 910 815 911 799Z"/>
    <path fill="#e4c17b" d="M981 757C987 747 999 745 1008 751 1017 757 1020 769 1015 779 1011 785 1011 787 1015 793 1021 803 1017 815 1007 819 997 823 985 819 981 811 979 807 979 803 979 799L971 797C969 795 971 791 975 787 981 781 983 777 979 771 977 766 978 761 981 757Z"/>
    <circle cx="947" cy="793" r="16" fill="#e4c17b"/>
  </g>
</svg>



## 相关资料

- GGUF：[Xylolabs/Unlimited-SVG-GGUF](https://huggingface.co/Xylolabs/Unlimited-SVG-GGUF)
- 国内镜像：[hf-mirror.com/Xylolabs/Unlimited-SVG-GGUF](https://hf-mirror.com/Xylolabs/Unlimited-SVG-GGUF/tree/main)
- 原版模型：[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)
- 项目主页：[unlimited-svg.github.io](https://unlimited-svg.github.io/)
- llama.cpp：[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)

## 小结

下 Q4_K_M 和视觉塔，给 llama.cpp 打上补丁编译一次，图片垫成 2048，用  `SVG:` 跑出来就是一份可编辑的 SVG。4GB 显存就能跑。图表用温度 0，照片用 0.6。

有问题欢迎在评论区留言。如果这期教程帮到了你，记得点赞、收藏、转发。