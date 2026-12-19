---
id: how-to-use-a-multimeter
title: "【译】如何使用万用表 —— 初学者指南"
description: "https://ohmwork.linjiejim.com/"
date: 2026.12.20 10:34
categories:
    - Others
tags: [Others, Electronics]
keywords: multimeter, current, voltage, resistance, continuity, voltmeter, ohmeter, ammeter
cover: /contents/how-to-use-a-multimeter/How-to-use-a-multimeter.jpg
---

- 原文地址：https://randomnerdtutorials.com/how-to-use-a-multimeter/
- 原文作者：[Random Nerd Tutorials](https://randomnerdtutorials.com/)

---

在这篇文章中，我们将向你展示如何使用万用表（multimeter）。这篇文章主要面向刚开始接触电子学、完全不知道如何使用万用表以及万用表有何用处的初学者。我们将探讨万用表上最常见的功能，以及如何测量电流（current）、电压（voltage）、电阻（resistance）和如何检查通断（continuity）。

![How to use a multimeter](https://alphahinex.github.io/contents/how-to-use-a-multimeter/How-to-use-a-multimeter.jpg)

**推荐阅读：** [50美元以下最佳万用表](https://makeradvisor.com/best-multimeters-under-50/)。

## 什么是万用表，为什么需要它？

万用表是电子学中绝对必需的测量工具。它结合了三个基本功能：电压表、欧姆表和电流表，在某些情况下还包括通断测试功能。

![Multimeter](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-1.jpg)

万用表让你能够了解电路中发生了什么。每当电路中出现问题时，万用表都能帮助你排查故障。在电子项目中，以下这些情况你会发现万用表很有用：

- 开关是否打开？
- 这根导线是导电的还是断了？
- 流过这个 LED 的电流是多少？
- 电池还剩多少电量？

这些问题和其他问题都可以借助万用表来解答。

## 选择万用表

你可以找到功能和精度各不相同的各种万用表。一个基础万用表大约 5 美元，可以测量电路中最简单但最重要的三个值：电压、电流和电阻。

然而你可以猜到，这种万用表用不了多久，而且不太精确。最适合你的万用表取决于你打算做什么、你是初学者还是专业电工，以及你的预算。

如果你需要帮助选择万用表，请查看我们在 [Maker Advisor](https://makeradvisor.com/) 上关于 [**50美元以下最佳万用表**](https://makeradvisor.com/best-multimeters-under-50/) 的文章。

## 熟悉万用表

万用表由四个基本部分组成：

- **显示屏**：这是显示测量结果的地方
- **选择旋钮**：用于选择你想测量的内容
- **端口**：这是你插入表笔的地方

![Multimeter sections](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-2.jpg)

- **表笔**：万用表配有两支表笔。通常一支是红色，另一支是黑色。

![Probes](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-3f.jpg)

**注意**：红色和黑色表笔之间没有任何区别，只是颜色不同。

因此，按照惯例：

- 黑色表笔始终连接到 COM 端口。
- 红色表笔根据你想测量的内容连接到其他端口之一。

### 端口

“**COM**”或“**–**”端口是黑色表笔应连接的端口。COM 表笔按惯例是黑色的。

![Ports](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-4.jpg)

- **10A** 用于测量大电流，大于 200mA
- **µAmA** 用于测量电流
- **VΩ** 用于测量电压和电阻以及测试通断

**这些端口可能因你使用的万用表而有所不同。**

## 测量电压

你可以测量直流电压或交流电压。V 加一条直线表示直流电压。

![DC voltage symbol](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-7.jpg)

V 加波浪线表示交流电压。

![AC voltage symbol](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-6.jpg)

测量电压的步骤：

1. 如果你测量的是交流电压，将模式设为带波浪线的 V；如果你测量的是直流电压，则设为带直线的 V。
2. 确保红色表笔连接到旁边标有 V 的端口。
3. 将红色表笔连接到元件的正极侧，即电流流入的那一侧。
4. 将 COM 表笔连接到元件的另一侧。
5. 读取显示屏上的数值。

**提示：** 测量电压时，你必须将万用表与被测元件并联。将万用表并联是指将每支表笔分别放在你想测量电压的元件的两个引脚上。

### 示例：测量电池电压

在这个示例中，我们将测量一节 1.5V 电池的电压。你知道大约会是 1.5V 。因此，你应该用选择旋钮选择一个能读取 1.5V 的量程。所以就这个万用表而言，你应该选择 2V 。如果你使用的是自动量程万用表，就不必担心需要选择哪个量程。

![Measuring a battery's voltage](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-8.jpg)

如果你不知道电压值是多少呢？如果你需要测量某物的电压，但不知道数值会落在哪个范围内，你需要尝试几个量程。

如果你选择的量程低于实际值，显示屏上会显示 1 ，如下图所示。1 表示电压高于你所选择的量程。

![Range too low](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-9.jpg)

如果你选择更高的量程，大多数时候你都能读到电压值，但精度会降低。

![Higher range](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-10.jpg)

**如果你交换红色和黑色表笔会怎样？**

不会发生任何危险。万用表上的读数数值相同，但会变成负数。

![Reversed probes](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-11.jpg)

### 示例：测量电路中的电压

在这个示例中，我们将向你展示如何测量一个简单电路中电阻两端的电压降（voltage drop）。这个示例电路点亮一个 LED 。

**提示：** 两个并联的元件共享电压，因此你应该将万用表表笔与被测元件并联。

搭建电路时，你需要串联一个 470 欧姆的电阻和 LED 到 9V 电池上。

测量电阻两端的电压降：

1. 你只需将红色表笔放在电阻的一个引脚上，黑色表笔放在电阻的另一个引脚上。
2. 红色表笔应连接到电流流入的那一侧。
3. 另外，别忘了确保表笔插在正确的端口中。

![Measuring voltage in a circuit](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-12.jpg)

## 测量电流

测量电流时你需要记住，串联的元件共享电流。因此，你需要将万用表与电路串联。

**提示：** 要将万用表串联，你需要将红色表笔放在一个元件的引脚上，黑色表笔放在下一个元件的引脚上。万用表的作用就像电路中的一根导线。如果你断开万用表，你的电路将无法工作。

在测量电流之前，确保你已经将红色表笔插入了正确的端口，在这个例子中是 µAmA 。下面的示例使用了与前一个示例相同的电路。万用表成为电路的一部分。

![Measuring current](https://alphahinex.github.io/contents/how-to-use-a-multimeter/c.jpg)

## 测量电阻

将红色表笔插入正确的端口，并将选择旋钮转到电阻档。然后，将表笔连接到电阻的引脚上。表笔的连接方式无关紧要，结果是一样的。

![Measuring resistance](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-14.jpg)

如你所见，这个 470Ω 的电阻只有 461Ω 。

## 检查通断

大多数万用表都提供一项功能，允许你测试电路的通断。这使你能够轻松检测诸如导线故障之类的错误。它还能帮助你检查电路的两个点是否相连。

要使用此功能，请选择看起来像扬声器的模式。

![Continuity mode](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-15.jpg)

### 通断测试是如何工作的？

如果两个点之间的电阻非常低，低于几欧姆，则这两个点在电气上是相连的，你会听到持续的声音。

如果声音不持续，或者你完全听不到声音，则说明你所测试的对象存在连接故障或根本没有连接。

**警告：** 测试通断时你应该关闭系统！关闭电源！

将两支表笔碰在一起，由于它们是相连的，你会听到持续的声音。

![Touch probes together](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-16.jpg)

要测试一根导线的通断，你只需将每支表笔连接到导线的两端即可。

![Testing continuity of a wire](https://alphahinex.github.io/contents/how-to-use-a-multimeter/Fig.-17.jpg)

## 总结

万用表是任何电子实验室中必不可少的工具。在这篇初学者指南中，我们向你展示了**如何使用万用表**。你已经学会了如何测量电压、电流和电阻，以及如何检查通断。

如果你正在寻找万用表，你可能会发现这篇文章很有用 [**50美元以下最佳万用表**](https://makeradvisor.com/best-multimeters-under-50/)。
