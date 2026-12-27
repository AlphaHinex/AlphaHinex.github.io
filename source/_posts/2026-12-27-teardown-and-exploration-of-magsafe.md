---
id: teardown-and-exploration-of-magsafe
title: "【译】拆解与探索 Apple 的 MagSafe 连接器"
description: "拆开 Mac 的 MagSafe 连接器，看看里面究竟有什么 —— Teardown and exploration of Apple's Magsafe connector"
date: 2026.12.27 10:26
categories:
    - Mac
tags: [Mac, Hardware]
keywords: MagSafe, MagSafe 2, Apple, teardown, 1-Wire, DS2413, charger, ID, Arduino, LED
cover: /contents/teardown-and-exploration-of-magsafe/1-magsafe_connector_labels.png
---

- 原文地址：https://www.righto.com/2013/06/teardown-and-exploration-of-magsafe.html
- 原文作者：[Ken Shirriff](https://www.righto.com/)

---

Have you ever wondered what's inside a Mac's Magsafe connector? What controls the light? How does the Mac know what kind of charger it is? This article looks inside the Magsafe connector and answers those questions.

你是否曾好奇过 Mac 的 MagSafe 连接器里究竟有什么？是什么在控制指示灯？Mac 又是如何识别充电器类型的？本文会带你深入 MagSafe 连接器内部，并逐一解答这些问题。

The Magsafe connector (introduced by Apple in 2006) is very convenient. It snaps on magnetically and disconnects if you pull on it. In addition it is symmetrical so you don't need to worry about what side is up. A small LED on the connector changes color to indicate the charging status.

MagSafe 连接器（Apple 于 2006 年推出）非常方便。它通过磁力吸附，一拉就能断开。此外它还是对称的，所以不必担心哪一面朝上。连接器上的一个小 LED 会改变颜色来指示充电状态。

The picture below shows the newer Magsafe 2 connector, which is slimmer. Note how the pins are arranged symmetrically; this allows the connector to be plugged in with either side on top. The charger and computer communicate through the adapter sense pin (also called the charge control pin), which this article will explain in detail below. The two ground pins are slightly longer than the others so they make contact first when you plug in the connector (the same as USB).

下图展示的是较新的 MagSafe 2 连接器，它更纤薄。注意引脚是如何对称排列的；这使得连接器正反两面都可以插入。充电器和电脑通过适配器检测引脚（也称充电控制引脚）进行通信，本文将在下文详细解释这一点。两个接地引脚比其他引脚略长，因此在插入连接器时它们会最先接触（与 USB 相同）。

![The pins of a Magsafe 2 connector. The pins are arranged symmetrically, so the connector can be plugged in either way.](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/1-magsafe_connector_labels.png)

*MagSafe 2 连接器的引脚。引脚呈对称排列，因此连接器正反两面均可插入。*

## MagSafe 连接器拆解（Magsafe connector teardown）

I had a Magsafe cable that malfunctioned, burning the power pins as you can see in the photo below, so I figured I'd tear it down and see what's inside. The connector below is an older Magsafe; notice the slightly different shape compared to the Magsafe 2 above. Also note that the middle adapter sense pin is much smaller than the pins, unlike the Magsafe 2.

我有一根出了故障的 MagSafe 线缆，它的电源引脚被烧坏了，如下图所示，于是我决定把它拆开看看里面有什么。下面的连接器是较老款的 MagSafe；注意它的形状与上面的 MagSafe 2 略有不同。另外，中间的适配器检测引脚比其余引脚小得多，这一点也与 MagSafe 2 不同。

![A Magsafe connector with burnt pins.](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/magsafe_charred.png)

*一个引脚被烧坏的 MagSafe 连接器。*

Removing the outer plastic shell reveals a block of soft waxy plastic, maybe polyethylene, that helps diffuse the light from the LEDs and protects the circuit underneath.

去掉外层塑料壳后，可以看到一块柔软的蜡状塑料，可能是聚乙烯，它有助于散射 LED 发出的光，并保护下面的电路。

![A Magsafe connector with the plastic case removed. In front is the metal holder of the pins. Behind it is the circuit board encased in plastic. The power cable exits from the back.](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/magsafe_inside.png)

*一个拆掉塑料外壳的 MagSafe 连接器。前方是固定引脚的金属支架，后方是包裹在塑料中的电路板。电源线从后部伸出。*

Cutting through the soft plastic block reveals a circuit board, protected by a thin clear plastic coating. The charger wires are soldered onto the back of this board. Only two wires - power and ground - go to the charger unit. There is no data communication via the adapter sense pin with the charger unit itself.

切开这块软塑料后，露出一块电路板，表面覆盖着一层透明的薄塑料保护层。充电器的导线焊接在这块板的背面。只有两根导线 —— 电源线和地线 —— 通向充电器本体。适配器检测引脚并不与充电器本体进行数据通信。

![After removing more plastic, the circuit board inside a Magsafe connector is visible. The power cable is soldered onto the board.](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/magsafe_inside2.png)

*去掉更多塑料后，MagSafe 连接器内部的电路板就显露出来了。电源线焊接在电路板上。*

Disassembling the connector shows the spring-loaded "Pogo pins" that form the physical connection to the Mac. The plastic pieces hold the pins in place. The block of metal on the left is not magnetized, but is attracted by the strong magnet in the Mac's connector.

拆开连接器后，可以看到构成与 Mac 物理连接的弹簧式“[Pogo 引脚](https://en.wikipedia.org/wiki/Pogo_pin)”（弹簧针）。塑料部件将引脚固定在原位。左侧的金属块本身没有磁性，但会被 Mac 端连接器中的强磁铁吸引。

![The spring-loaded 'pogo pins' inside a Magsafe connector.](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/magsafe_connector_exploded.png)

The circuit board inside the Magsafe connector is very small, as you can see below. In the middle are two LEDs, orange/red and green. Two identical LEDs are on the other side. The tiny chip on the left is a DS2413 1-Wire Dual Channel Addressable Switch. This chip has two functions. It switches the status LEDs on and off (that's the "dual channel switch" part). It also provides the ID value to the Mac indicating the charger specifications and serial number.

正如你在下面看到的，MagSafe 连接器内部的电路板非常小。中间是两颗 LED，一颗橙/红色，一颗绿色。另一面还有两颗相同的 LED。左侧那颗微小的芯片是 [DS2413 1-Wire 双通道可寻址开关](http://www.maximintegrated.com/datasheet/index.mvp/id/4588)。这颗芯片有两个功能。一是控制状态指示 LED 的亮灭（这就是“双通道开关”的部分）。二是向 Mac 提供 ID 值，表明充电器的规格和序列号。

![The circuit board inside a Magsafe connector is very small. There are two LEDs on each side. The chip is a DS2413 1-Wire switch.](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/1-magsafe_on_penny.png)

The chip uses the 1-Wire protocol, which is a clever system for connecting low-speed devices through a single wire (plus ground). The 1-Wire system is convenient here since the Mac can communicate with the Magsafe through the single adapter sense pin.

这颗芯片使用 [1-Wire 协议](https://en.wikipedia.org/wiki/1-Wire)，这是一个巧妙的系统，可以通过单根导线（加上地线）连接低速设备。1-Wire 系统在这里很方便，因为 Mac 可以通过单一的适配器检测引脚与 MagSafe 通信。

## 理解充电器的 ID 代码（Understanding the charger's ID code）

You can easily pull up the charger information on a Mac (Go to "About this Mac", "More Info...", "System Report...", "Power"), but much of the information is puzzling. The wattage and serial number make sense, but what about the ID, Revision, and Family? It turns out that these are part of the 1-Wire protocol used by the chip inside the connector.

在 Mac 上你可以轻松查看充电器信息（依次进入“关于本机”、“更多信息…”、“系统报告…”、“电源”），但其中很多信息令人费解。瓦数和序列号很好理解，但 ID、Revision 和 Family 又是什么呢？原来，它们都是连接器内部芯片所用 1-Wire 协议的一部分。

Every chip in the 1-Wire family has a unique 64-bit ID that is individually laser-programmed into the chip. In the 1-Wire standard, the 64-bit ID consists of an 8-bit family code identifying the type of 1-Wire device, a 48-bit unique serial number, and an 8-bit non-cryptographic CRC checksum that verifies the ID number is correct. Companies (such as Apple) can customize the ID numbers: the top 12 bits of the serial number are used as a customer ID, the next 12 bits are data specified by the customer, and the remaining 24 bits are the serial number.

1-Wire 系列中的每颗芯片都有一个唯一的 64 位 ID，由激光单独烧录进芯片。在 [1-Wire 标准](http://www.maximintegrated.com/app-notes/index.mvp/id/1796)中，64 位 ID 由三部分组成：标识 1-Wire 设备类型的 8 位 family code、48 位唯一序列号，以及用于校验 ID 编号是否正确的 8 位非加密 CRC 校验和。公司（如 Apple）可以[自定义](http://pdfserv.maximintegrated.com/en/an/AN937.pdf) ID 编号：序列号的前 12 位用作客户 ID，接下来的 12 位是客户指定的数据，剩余的 24 位是序列号。

With this information, the Mac's AC charger information now makes sense and the diagram below shows how the 64-bit ID maps onto the charger information. The ID field 100 is the customer ID indicating Apple. The wattage and revision are in the 12 bits of customer data (hex 3C is 60 decimal, indicating 60 watts). The Family code BA is the 1-Wire family code for the DS2413 chip. Thus, much of the AC charger information presented by the Mac is actually low-level information about the 1-Wire chip.

有了这些信息，Mac 显示的 AC 充电器信息就说得通了，下图展示了 64 位 ID 如何映射到这些充电器信息上。ID 字段 100 是表示 Apple 的客户 ID。瓦数和修订版本位于 12 位客户数据中（十六进制 3C 即十进制 60，表示 60 瓦）。Family code BA 是 DS2413 芯片的 [1-Wire family code](http://www.maximintegrated.com/app-notes/index.mvp/id/155)。因此，Mac 显示的 AC 充电器信息中，很大一部分实际上是关于这颗 1-Wire 芯片的底层信息。

![The 1-Wire chip inside a Magsafe connector has a 64-bit ID code. This ID maps directly onto the charger properties displayed under 'About this Mac'.](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/60W_diagram.png)

*The 1-Wire chip inside a Magsafe connector has a 64-bit ID code. This ID maps directly onto the charger properties displayed under 'About this Mac'.*

*MagSafe 连接器内部的 1-Wire 芯片有一个 64 位 ID 代码。这个 ID 直接映射到“关于本机”中显示的充电器属性。*

There are a few complications as the diagram below shows. Later chargers use the family code 85 for some reason. This doesn't indicate an 85 watt charger. It also doesn't indicate the family of the 1-Wire device, so it may be an arbitrary number. For Magsafe 2 chargers, the customer ID is 7A1 for a 45 watt charger, 921 for a 60 watt charger, and AA1 for an 85 watt charger. It's strange to use separate customer IDs for the different models. Even stranger, for an 85 watt charger the wattage field in the ID contains 60 (3C hex) not 85, even though 85 watts shows up on the info screen. The Revision is also dropped from the info screen for later chargers.

下图所示里还有一些复杂的情况。较晚的充电器出于某种原因使用了 family code 85。这并不表示它是 85 瓦充电器。它也不表示 1-Wire 设备所属的系列，所以这可能只是一个任意数字。对于 MagSafe 2 充电器，45 瓦充电器的客户 ID 是 7A1，60 瓦的是 921，85 瓦的是 AA1。为不同型号使用不同的客户 ID 很奇怪。更奇怪的是，对于 85 瓦充电器，ID 中的瓦数字段填的是 60（十六进制 3C）而不是 85，尽管信息屏幕上显示的是 85 瓦。此外，较晚的充电器在信息屏幕中也不再显示 Revision。

![In a Magsafe 2 connector, the 64-bit ID maps onto the charger properties displayed under 'About this Mac'. For some reason, the 'Customer data' gives a lower wattage.](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/85W_diagram.png)

*In a Magsafe 2 connector, the 64-bit ID maps onto the charger properties displayed under 'About this Mac'. For some reason, the 'Customer data' gives a lower wattage.*

*在 MagSafe 2 连接器中，64 位 ID 映射到“关于本机”中显示的充电器属性上。不知为何，“客户数据”给出的瓦数偏低。*

## 如何读取 ID 编号（How to read the ID number）

It's very easy to read the ID number from a Magsafe connector using an Arduino board and a single 2K pullup resistor, along with Paul Stoffregen's Arduino 1-Wire library and a simple Arduino program.

使用一块 [Arduino 开发板](http://www.arduino.cc/)和一只 2K 上拉电阻，再配合 Paul Stoffregen 的 [Arduino 1-Wire 库](http://www.pjrc.com/teensy/td_libs_OneWire.html)以及一个[简单的 Arduino 程序](https://static.righto.com/files/magsafe_read.ino)，就可以非常轻松地从 MagSafe 连接器读取 ID 编号。

![The circuit to access a 1-Wire chip from an Arduino is trivial - just a 2K pullup resistor.](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/onewire_circuit.png)

*The circuit to access a 1-Wire chip from an Arduino is trivial - just a 2K pullup resistor.*

*从 Arduino 访问 1-Wire 芯片的电路非常简单 —— 只需要一只 2K 上拉电阻。*

Touching the ground wire to an outer ground pin of the Magsafe connector and the data wire to the inner adapter sense pin will let the Arduino immediately read and display the 64-bit ID number. The charger does not need to be plugged in to the wall - and in fact I recommend not plugging it in - since one interesting feature of the 1-Wire protocol is the device can power itself parasitically off the data wire, without a separate power source.

将地线接触 MagSafe 连接器外侧的接地引脚，并将数据线接触内侧的适配器检测引脚，Arduino 就能立即读取并显示 64 位 ID 编号。充电器不需要插入墙上插座 —— 事实上我建议不要插 —— 因为 1-Wire 协议有一个有趣的特点：设备可以从数据线上“寄生”取电，而不需要单独的电源。

![The 64-bit ID can be read out of a Magsafe connector by probing the outer pin with ground, and the middle pin with the 1-Wire data line.](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/magsafe_probing.png)

*The 64-bit ID can be read out of a Magsafe connector by probing the outer pin with ground, and the middle pin with the 1-Wire data line.*

*只要将外侧引脚接地、中间的引脚接 1-Wire 数据线，就可以从 MagSafe 连接器中读出 64 位 ID。*

To make things more convenient, the serial number can be displayed on an LCD display. The circuit looks complicated, but it's just a tangle of wires connecting the LCD display. Using a simple program, the 64-bit ID number is displayed on the bottom line of the display. The top line is a legend indicating the components of the code: "cc" CRC check, "id." customer id, "ww" wattage, "r" revision, "serial" serial number, and "ff" family. The number below corresponds to an 85 watt charger (55 hex = 85 decimal).

为了方便，还可以将序列号显示在 LCD 显示屏上。电路看起来复杂，其实只是一团 [连接 LCD 显示屏](http://www.dreamdealer.nl/tutorials/connecting_a_1602a_lcd_display_and_a_light_sensor_to_arduino_uno.html)的导线。使用[一个简单的程序](https://static.righto.com/files/magsafe_lcd.ino)，64 位 ID 编号就会显示在屏幕的最后一行。第一行的图例说明了代码的各个组成部分：“cc” 表示 CRC 校验，“id.” 表示客户 ID，“ww” 表示瓦数，“r” 表示修订版本，“serial” 表示序列号，“ff” 表示 family。下面的数字对应一个 85 瓦充电器（十六进制 55 = 十进制 85）。

![A 1-Wire ID reader with LCD display. Touching the wires to the contacts of the Magsafe connector displays the ID code on the bottom line of the display. The top line indicates the components of the code: CRC check, customer id, wattage, revision, serial number, and family.](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/magsafe_lcd_reader.png)

*A 1-Wire ID reader with LCD display. Touching the wires to the contacts of the Magsafe connector displays the ID code on the bottom line of the display. The top line indicates the components of the code: CRC check, customer id, wattage, revision, serial number, and family.*

*带 LCD 显示屏的 1-Wire ID 读取器。将导线触到 MagSafe 连接器的触点上，显示屏最后一行就会显示 ID 代码。第一行标明代码的各个组成部分：CRC 校验、客户 ID、瓦数、修订版本、序列号和 family。*

## 控制 MagSafe 状态指示灯（Controlling the Magsafe status light）

The Mac controls the status light in the Magsafe connector by sending commands through the adapter sense pin to the 1-Wire DS2413 switch IC to turn the two pairs of LEDs on or off. By sending the appropriate commands to the IC through the adapter sense pin, an Arduino can control the LEDs as desired.

Mac 通过适配器检测引脚向 1-Wire DS2413 开关芯片发送命令，来控制 MagSafe 连接器中的状态灯，即打开或关闭两组 LED。通过适配器检测引脚向该芯片发送相应的命令，Arduino 就可以随心所欲地控制这些 LED。

![MagSafe status LEDs](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/magsafe-animated-small.gif)

The picture below demonstrates the setup. The same simple resistor circuit as before is used to communicate with the chip, along with a simple Arduino program that sends commands via the 1-Wire protocol. These commands are described in the DS2413 datasheet but should be obvious from the program code.

下图展示了这个实验装置。与之前一样，使用同样简单的电阻电路与芯片通信，再配合一个通过 1-Wire 协议发送命令的 [简单 Arduino 程序](https://static.righto.com/files/magsafe_blink.ino)。这些命令在 [DS2413 数据手册](http://datasheets.maximintegrated.com/en/ds/DS2413.pdf) 中有描述，但从程序代码中也能一目了然。

I used a cable removed from a dead charger for simplicity. The LEDs are normally powered by the charger's voltage, which I simulated with two 9-volt batteries. To hook the Arduino to the connector, this time I used a Mac DC input board that I got on eBay; this is the board in a Mac that the Magsafe connector plugs into. The only purpose of the board here is to give me a safer way to attach the wires than poking at the pins.

为了简单起见，我使用了一根从坏充电器上拆下的线缆。LED 通常由充电器的电压供电，我用两节 9 伏电池来模拟。为了把 Arduino 接到连接器上，这次我使用了一块从 eBay 买来的 Mac 直流输入端电路板；这就是 Mac 上用来插入 MagSafe 连接器的那块板。这块板在这里的唯一作用，是让我能更安全地连接导线，而不是直接用探针去戳引脚。

![MagSafe status LEDs controlled by Arduino](https://alphahinex.github.io/contents/teardown-and-exploration-of-magsafe/magsafe-animated.gif)

The connector contains a pair of orange/red LEDs and a pair of green LEDs, which can be switched on and off independently. When both pairs are lit, the resulting color is yellow. Thus, the connector can display three colors. The Arduino program cycles through the three colors and off, as you can see from the pictures above.

连接器中有一对橙/红色 LED 和一对绿色 LED，它们可以独立开关。当两对都亮起时，混合出的颜色是黄色。因此，这个连接器可以显示三种颜色。如上面的图片所示，Arduino 程序会循环切换这三种颜色和熄灭状态。

## 充电器启动过程（The charger startup process）

When the Magsafe connector is plugged into a Mac, a lot more happens than you might expect. I believe the following steps take place:

1. The charger provides a very low current (about 100 µA) 6 volt signal on the power pins (3 volts for Magsafe 2).
2. When the Magsafe connector is plugged into the Mac, the Mac applies a resistive load (e.g. 39.41KΩ), pulling the power input low to about 1.7 volts.
3. The charger detects the power input has been pulled low, but not too low. (A short or a significant load will not enable the charger.) After exactly one second, the charger switches to full voltage (14.85 to 20 volts depending on model and wattage). There's a 16-bit microprocessor inside the charger to control this and other charger functions.
4. The Mac detects the full voltage on the power input and reads the charger ID using the 1-Wire protocol.
5. If the Mac is happy with the charger ID, it switches the power input to the internal power conversion circuit and starts using the input power. The Mac switches on the appropriate LED on the connector using the 1-Wire protocol.

当 MagSafe 连接器插入 Mac 时，发生的事情比你想象的要多得多。我认为会发生以下步骤：

1. 充电器在电源引脚上提供一个电流极低（约 100 µA）的 6 伏信号（MagSafe 2 为 3 伏）。
2. 当 MagSafe 连接器插入 Mac 时，Mac 会施加一个电阻负载（例如 39.41KΩ），把电源输入拉低到约 1.7 伏。
3. 充电器检测到电源输入被拉低，但又没有低过头。（短路或过大的负载不会启用充电器。）整整一秒后，充电器切换到全电压（14.85 到 20 伏，具体取决于型号和瓦数）。充电器内部有一个 16 位微处理器来控制这一过程和其他充电器功能。
4. Mac 检测到电源输入上的全电压，并使用 1-Wire 协议读取充电器 ID。
5. 如果 Mac 对充电器 ID 满意，它会把电源输入切换到内部电源转换电路，并开始使用输入电源。Mac 通过 1-Wire 协议点亮连接器上相应的 LED。

This process explains why there is a delay of a second after you connect the charger before the light turns on and the computer indicates the battery is charging. It also explains why if you measure the charger output with a voltmeter, you don't find much voltage.

这个过程解释了为什么接通充电器后，要等上一秒指示灯才会亮起、电脑才显示正在为电池充电。它也解释了为什么用电压表测量充电器输出时，几乎测不到什么电压。

The complex sequence of steps provides more safety than a typical charger. Because the charger is providing extremeley low current at first, there is less risk of shorting something out while attaching the connector. Since the charger waits a full second before powering up, the Magsafe connector is likely to be firmly attached by the time full power is applied. The safety feature are not foolproof, though, as the burnt-up connector I tore apart shows.

这一系列复杂的步骤比典型充电器提供了更多的安全保障。由于充电器一开始只提供极低的电流，在接上连接器时把什么东西短路的风险就更小。由于充电器要等整整一秒才上电，到全功率施加时，MagSafe 连接器很可能已经牢牢吸附好了。不过，这些安全特性并非万无一失，我拆开的那个烧毁的连接器就是明证。

## 请勿在家中尝试（Don't try this at home）

Warning: I recommend you don't try any of these experiments. 85 watts is enough to do lots of damage: blow out your Mac's DC input board, send flames out of a component, blow fuses, or vaporize PC traces, and that's just the things I've had happen to me. The Mac and charger both have various protection mechanisms, but they won't take care of everything. Poking at your charger while it's plugged in is a high-risk activity.

警告：我建议你不要尝试这些实验。85 瓦足以造成大量破坏：烧毁你 Mac 的直流输入端电路板、让某个元件喷出火焰、烧断保险丝，或者把电路板走线直接汽化 —— 而这还只是我亲身遇到过的情况。Mac 和充电器都有各种保护机制，但它们无法应对所有情况。在充电器插着电的时候去戳它，是一项高风险操作。

Reading your charger's ID by probing the pins while it's not plugged in is considerably safer, but I can't guarantee it. If you mess up your charger, computer or Arduino you're on your own.

在充电器不插电的情况下，通过探测引脚来读取它的 ID 要安全得多，但我无法保证万无一失。如果你把自己的充电器、电脑或 Arduino 搞坏了，后果自负。

## 结论（Conclusions）

There's more to the Magsafe charger connector than you might expect. The center pin of the connector - the adapter sense pin - controls a tiny chip that both identifies the charger and controls the status LED. It is part of a complex interaction between the charger and the Mac. Using an Arduino microcontroller, this chip can be accessed and controlled using the 1-Wire protocol. Is this useful? Not really, but hopefully you found it interesting.

MagSafe 充电连接器里的东西比你想象的要多。连接器中间的引脚 —— 适配器检测引脚 —— 控制着一颗微小的芯片，它既能识别充电器，又能控制状态指示 LED。它是充电器与 Mac 之间复杂交互的一部分。借助 Arduino 微控制器，可以通过 1-Wire 协议访问并控制这颗芯片。这有什么用吗？其实没什么用，但希望你觉得它有趣。
