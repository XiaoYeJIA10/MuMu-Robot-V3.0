## 视频链接：
[抖音视频--功能演示及介绍](https://v.douyin.com/81mPifgFVjs/)
## 项目简介
MuMu V3.0 升级成了一台用**纸壳 + STM32最小系统板+SU-03T语音板**就能做出来的桌面小机器人。主控是 STM32F103C8T6，外接一块离线语音识别模块、两颗 SG90 舵机、一块 0.96 寸 OLED 和两路红外传感器，另配M38蓝牙模块能连接手机播放音乐。它能点头、抬手、摇头；动态随机表情；手势跟踪。
![封面](https://github.com/XiaoYeJIA10/MuMu-Robot-V3.0/blob/main/MuMu%20V3.0%20%E6%8A%96%E9%9F%B3%E5%B0%81%E9%9D%A2.png?raw=true)
![机器人主视图.jpg](https://image.lceda.cn/oshwhub/pullImage/b8293277bc824e4abb663097c191df63.jpg)
## 项目功能
* **语音交互**：
①「立正」→ 点头   （Y 轴 90°→70°→110°→70°→90°，2 秒）；
②「招呼」→ 抬头   （抬起到 110° 保持 2 秒再缓慢放下）；
③「稍息」→ 摇头   （X 轴 100°→50°→150°→50°→100°，2 秒）。

* **随机表情**：开心、惊讶、左右张望、无聊、生气 **5 种表情**动画随机切换，不会连续重复同一个；表情播放过程中收到新指令会立刻打断。

* **手势跟随**：左右上方各有一颗**红外传感器**，手靠近哪一侧，头部 + 手臂就朝哪一侧转动；手停在正中间时保持当前姿态；到达安全角度边界后锁定，不再硬顶；手离开约 1.5 秒后平滑回到初始姿态。

* **蓝牙音乐**：内置M38模块可连接手机蓝牙播放音乐，具体连接请见主包的**MuMu V2.0教程**相关部分。

## 项目参数
| 项目   | 参数                                                                                          |
| ---- | ------------------------------------------------------------------------------------------- |
| 主控   | STM32F103C8T6（72 MHz，64 KB Flash，20 KB RAM），标准外设库，Keil MDK5                                 |
| 舵机   | 2 × SG90；PA2（TIM2_CH3）点头 / 俯仰 Y，PA3（TIM2_CH4）摇头 / 水平 X；50 Hz PWM，0.5–2.5 ms 对应 0–180°       |
| 语音识别 | 离线语音模块（SU-03T），接 USART1（PA9 TX / PA10 RX），9600 8N1，单字节指令 `0x31` 立正 / `0x32` 打招呼 / `0x34` 稍息 |
| 显示   | 0.96 寸 OLED 128×64（SSD1306），软件 I2C：PB8 = SCL、PB9 = SDA                                      |
| 手势传感 | 2 路红外反射模块，低电平触发：PB10（左上 A）、PB11（右上 B）                                                       |
| 电源   | 3.7 V 锂电池，主控板集成 IP5306 充放电与 5 V 升压，给舵机和语音板供电                                                |
| 外壳   | 纸壳版按图纸裁剪粘接                     |
| 跟随范围 | X 轴 70°–130°，Y 轴 75°–110°                                                                   |

**主要物料**：MuMu 主控板 PCB、语音板 PCB、SU-03T 语音模块（含喇叭、咪头）、0.96 寸 OLED、SG90 舵机 ×2、红外模块 ×2、3.7 V 锂电池、ST-Link 下载器、M3 铜柱、杜邦线、纸壳与双面胶。所有 PCB 工程、Gerber、固件和都在 `MuMu V3.0资料包/` 中，见文末「资料包说明」。

## 复刻步骤

**第 1 步：备料**。按「整体框图」清点物料，主控板、语音板可直接用资料包里的 Gerber 打板，焊接方式见 `立创EDA工程/`
![整体框图.png](https://image.lceda.cn/oshwhub/pullImage/83a5bea02f1b4a6b84f8390d5a594035.png)
**第 2 步：做外壳（纸壳版）**。 
按尺寸图纸裁剪纸壳：正脸 55×45（挖 25×17 视窗）、头顶 55×45、后背 55×45、左右侧各 45×45，额头装饰件造型可自定义。

![机器人图纸参考.png](https://github.com/XiaoYeJIA10/MuMu-Robot-V3.0/blob/main/%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%9B%BE%E7%BA%B8%E5%8F%82%E8%80%83.png?raw=true)

![纸壳正视.jpg](https://image.lceda.cn/oshwhub/pullImage/18cecfc20e8046159dda62edb26ce103.jpg)
![纸壳侧视.jpg](https://image.lceda.cn/oshwhub/pullImage/8b4aaae3bc1943ad92e5f9a5c9bff575.jpg)
![纸壳内部粘胶.jpg](https://image.lceda.cn/oshwhub/pullImage/1bc2230f039b4bcf8c21de68bd1ee4d4.jpg)
图：纸壳头部展开尺寸（单位 mm）与装配示意

**第 3 步：装舵机并校准中位**。把两颗 SG90 固定进头部，**先烧录好主控固件、上电让舵机自动回到初始角度，再拧上舵盘**，否则装上后容易顶齿或撞壳。
![舵机连接图.jpg](https://image.lceda.cn/oshwhub/pullImage/3ff1ddd6f7454195a635d98abe927021.jpg)
![舵机位置校正.jpg](https://image.lceda.cn/oshwhub/pullImage/76846f257b1549c1926d40005dceeab4.jpg)
![舵机与纸壳装配示意图.jpg](https://github.com/XiaoYeJIA10/MuMu-Robot-V3.0/blob/main/%E8%88%B5%E6%9C%BA%E4%B8%8E%E7%BA%B8%E5%A3%B3%E8%A3%85%E9%85%8D%E7%A4%BA%E6%84%8F%E5%9B%BE.jpg?raw=true)
图：纸壳内部舵机安装位置与舵盘位置校正

**第 4 步：装屏幕**。OLED 模组从纸壳内侧贴进 25×17 视窗，排线走头部内腔，用双面胶/泡棉固定。
![OLED连接示意(1).jpg](https://image.lceda.cn/oshwhub/pullImage/21d31450af6b4f69b71e9d307de05e89.jpg)
![OLED屏幕装配.jpg](https://image.lceda.cn/oshwhub/pullImage/4306cfe45e1141e29ab4700ee597e322.jpg)
![OLED装配示意图.jpg](https://image.lceda.cn/oshwhub/pullImage/68d3af3125674c0c95cc7c4665b5ff40.jpg)
图：OLED 装配示意

**第 5 步：连接电路**。按引脚表把 OLED、语音板、两路红外、锂电池和控制板连起来，舵机插到主控板 PA2 / PA3 对应的舵机口。

| 外设        | 主控引脚       | 备注                        |
| --------- | ---------- | ------------------------- |
| 左舵机（点头 Y） | PA2        | TIM2_CH3，橙线信号，红 5 V，棕 GND |
| 右舵机（摇头 X） | PA3        | TIM2_CH4                  |
| 语音板       | PA9 / PA10 | USART1，交叉接 TX/RX，共地       |
| OLED      | PB8 / PB9  | SCL / SDA                 |
| 左红外 A     | PB10       | 低电平有效                     |
| 右红外 B     | PB11       | 低电平有效                     |


![主控板与语音板连接.jpg](https://image.lceda.cn/oshwhub/pullImage/3557164b29b542dd986dd32bf88a8a23.jpg)
图：主控板与语音板连接

![左红外模块连接.jpg](https://image.lceda.cn/oshwhub/pullImage/ccca5e384987452c9d6a7102cd041876.jpg)
![红外装配效果.jpg](https://image.lceda.cn/oshwhub/pullImage/d9847accdb704836815984b9e8faa3d7.jpg)
![红外侧视.jpg](https://image.lceda.cn/oshwhub/pullImage/2f97e1c532cb476cbb3407aa7b46729a.jpg)
![红外连接线示意.jpg](https://image.lceda.cn/oshwhub/pullImage/6c95f5ff46634b2a8fd936d52de3c515.jpg)
红外仅需三根线，VCC+GND+OUT，VCC均接3.3V，OUT分别是**头部左上红外接PA10、头部右上红外接PA11**，可查看PCB丝印进行杜邦线飞线连接。
图：左右红外模块连接

![锂电池连接.jpg](https://image.lceda.cn/oshwhub/pullImage/11b41620a95e437b80d2533f4284f6af.jpg)
图：锂电池接入主控板

**第 6 步：烧录固件**。

* 主控：Keil MDK5 打开 `MuMu V3.0资料包/All_code/src/Project.uvprojx`，编译后用 ST-Link（SWD：SWCLK/SWDIO/GND/3.3V）下载。
* 语音模块：运行 `语音固件与烧录工具/语音模块烧录工具/UniOneUpdateTool.exe`，加载 `jx_su_03t_release_update.bin` 烧录（操作见同目录 `USB_Update_Tool_User_Guide.pdf`）。

![STM32主控固件烧录界面.png](https://image.lceda.cn/oshwhub/pullImage/dc79a4701c0c4af59897d7a976347931.png)
![STM32主控固件烧录实物.jpg](https://image.lceda.cn/oshwhub/pullImage/fa4824b420e643a4aacbf31d6f1268fc.jpg)
![主控板.jpg](https://image.lceda.cn/oshwhub/pullImage/a59b8b74cad048d48a788eed513286db.jpg)
图：STM32 主控烧录界面

![语音固件烧录界面.png](https://image.lceda.cn/oshwhub/pullImage/a55c69ef223d4916bc34232098141194.png)
![语音固件烧录实物.jpg](https://image.lceda.cn/oshwhub/pullImage/fe5c0319a2564c648df6e75d44434869.jpg)
![语音板.jpg](https://image.lceda.cn/oshwhub/pullImage/ca2d324c36b54c2388f31e8ae8771915.jpg)
图：语音固件烧录界面（**烧录时，5V引脚需要拔插2s才能识别**）

**第 7 步：上电测试**。第一次上电耳朵贴近能听到舵机归位声，屏幕亮起表情。依次说三条指令、再把手放到左右红外前方验证跟随与回位即可。
![机器人上电效果.jpg](https://image.lceda.cn/oshwhub/pullImage/8dfce720b15041ec9df768b6e30c2d21.jpg)
## 原理解析（硬件说明）

整机由六个部分组成：**电源、主控、语音交互、表情显示、舵机执行、手势传感**。语音模块负责“听”，红外传感器负责“看”，STM32 负责把两者翻译成舵机角度和屏幕动画。
**1. 主控部分**：主控板为 40×40 mm 四层板，板载 STM32F103C8T6、IP5306 锂电电源管理、5 V 升压电路和舵机/模块排针。选型原因很简单：F103 有四路以上 16 位定时器，两路硬件 PWM 输出舵机信号、一路定时中断跑动作时序，资源刚好够用且资料最多。原理图和 PCB 见 `立创EDA工程/ProPrj_【MuMu】桌面Robot（三维版）_2026-12-23.epro2`。
**2. 电源部分**：单节 3.7 V 锂电池经 IP5306 升压到 5 V，直接供两颗 SG90 和语音板；5 V 再经 LDO 降到 3.3 V 给 STM32 和 OLED。舵机启动瞬间电流较大，锂电池比 USB 供电更稳，复刻时不要用电脑 USB 直接带两颗舵机同时动。
**3. 语音交互部分**：SU-03T 离线语音模块自带麦克风和喇叭接口，识别结果通过串口直接发单字节命令。主控用 USART1 以 9600 波特率接收，中断里只记录命令码、主循环再执行，避免在中断里做耗时动作。语音板 Gerber 与词条修改方式都在 `语音固件与烧录工具/`。
**4. 舵机执行部分**：SG90 的标准控制信号是周期 20 ms、高电平 0.5–2.5 ms 的 PWM。代码里 `Compare = 角度 × 2000 / 180 + 500`，刚好把 0–180° 线性映射到 500–2500 µs。两颗舵机一上一下藏在外壳里，一颗负责点头（俯仰 Y），一颗负责摇头（水平 X）。
**5. 表情显示部分**：OLED 用软件 I2C 驱动，屏幕 128×64。表情不是贴图，而是用圆角矩形画出来的一对眼睛：固定眼宽 26、眼高 30、中心 y=32、左右眼 x=34 与 x=94，再通过改变上下位置、宽度、左右偏移做出眨眼、瞪眼、左右看、眯眼、皱眉等动画帧。
**6. 手势传感部分**：两路红外反射模块输出开关量，手靠近时输出低电平。代码根据 A/B 两路的组合判断手的方位：两路都触发说明手在正中间，保持不动；只触发 A（左上）则 Y 和 X 各加 1°；只触发 B（右上）则 Y 加 1°、X 减 1°。每 2 个节拍（40 ms）走一步，慢速平滑地跟随。

## 软件代码

固件为 Keil MDK5 工程，标准外设库，目录结构：

```
All_code/src/
├─ User/main.c            主程序：初始化、指令分发
├─ HardWare/
│   ├─ PWM.c               TIM2 CH3/CH4 → PA2/PA3，50 Hz 舵机 PWM
│   ├─ Servo.c             动作引擎：点头/摇头/招手插值 + 手势跟随（TIM3 20 ms 中断）
│   ├─ BlueTooth.c         语音板串口：USART1 9600，RXNE 中断收指令
│   ├─ OLED.c / OLED_Data.c 0.96 寸 OLED 驱动（软件 I2C，PB8/PB9）与字库
│   ├─ Face_Config.c       5 种表情动画与随机调度
│   └─ Delay.c             延时
├─ Start/  Library/        STM32F10x 启动文件与外设库
└─ Project.uvprojx         Keil 工程
```

**（1）指令分发（`main.c`）**：主循环只做一件事——取一条指令、启动对应动作；没有指令时播放随机表情。

```c
while (1) {
    Command = BlueTooth_GetCommand();
    switch (Command) {
        case 0x31: Servo_StartNod(70.0f, 110.0f, 2000); break;      /* 立正：点头 */
        case 0x32: Servo_StartGreet(110.0f, 1000, 2000, 1000); break; /* 打招呼：抬 1s 停 2s 回 1s */
        case 0x34: Servo_StartShakeHead(50.0f, 150.0f, 2000); break;  /* 稍息：摇头 */
        default:   MuMuFace_PlayRandomEmotion(); break;               /* 空闲：随机表情 */
    }
}
```

**（2）串口收指令（`BlueTooth.c`）**：USART1 初始化后开启 RXNE 中断，中断只做一件事——把 `0x31/0x32/0x34` 存进 `volatile` 变量；取指令时短暂关中断读出并清零，保证主循环和中断不会抢同一个字节。

**（3）舵机 PWM（`PWM.c`）**：TIM2 时钟 72 MHz，预分频 72-1 得到 1 MHz 计数，自动重装 20000-1 得到 20 ms 周期。角度换算：

```c
PWM_SetCompare3((uint16_t)((uint32_t)Angle * 2000u / 180u + 500u)); /* 0°→500, 180°→2500 */
```

**（4）非阻塞动作引擎（`Servo.c`）**：TIM3 配置为 72 MHz / 7200 = 10 kHz，重装 200，即每 20 ms 进一次中断。中断里维护 `MuMu_ServoElapsedMs`，用 `Servo_Interpolate(起始角, 目标角, 已用时间, 总时长)` 做线性插值：

* **点头**：2 秒拆成 4 段：起始→70°→110°→70°→回到初始 90°；
* **摇头**：2 秒拆成 4 段：起始→50°→150°→50°→回到初始 100°；
* **打招呼**：抬到 110°（1 s）→ 保持（2 s）→ 回到 90°（1 s）；
* 动作结束后自动回初始角；新指令到来时 `Servo_PrepareAction()` 以**当前角度**为起点重新计时，所以动作之间可以无缝打断，不会跳变。

**（5）手势跟随（`Servo.c`）**：动作空闲时 TIM3 中断调用 `Servo_UpdateHandTracking()`。PB10/PB11 读到低电平视为触发，按 A/B 组合每 40 ms 调整 1°；超出安全范围（X 70–130、Y 75–110）时锁定当前姿态不再继续转；连续 1.5 秒（75 个节拍）没有触发则进入回位模式，每 40 ms 往初始角回 2°，完全回位后解锁。

**（6）表情动画（`Face_Config.c`）**：用状态变量生成伪随机数 `% 5` 选表情并保证不与上一次重复；5 种动画各自是一组预先写好的眼睛参数帧数组（高度、宽度、偏移），逐帧刷新屏幕，单次播放约 1 秒，可连播两遍；每帧之间检查 `BlueTooth_HasCommand()`，有指令立即退出。

## 注意事项

* **先校中位再装舵盘**：舵机上电初始角是左 90°、右 100°，务必先让固件跑起来再装舵盘，否则通电瞬间会顶到头或把纸壳撑裂。
* **舵机与主控共地**：语音板、OLED、红外模块和主控必须共地，否则串口收不到指令或红外一直误触发。
* **语音板接线交叉**：语音板 TX 接 PA10、RX 接 PA9，波特率固定 9600。
* **红外灵敏度**：模块上的电位器可以调触发距离，装好后分别用左右手测试，避免手在远处就触发、或贴近才反应。
* **舵机供电**：不要用电脑 USB 口直接带两颗舵机，建议用锂电池经板载升压供电；调试时可以只插一路舵机。
* **纸壳避让**：纸壳版在头部与底座之间要给舵机留出转动空间，粘接时先试装再上胶；OLED 排线和红外线要固定，防止动作时被拽掉。
* **上电顺序**：先烧录语音固件再烧录主控，最后接电池；主控板侧按键用于开关机。
> 复刻中遇到问题，优先核对：TX/RX 是否交叉、红外电位器是否调到位、舵机初始角是否校准。

我是硬件小烨JIA，教程制作不易，如有不足还望各位海涵，欢迎大家提出建议与批评。最后，恳请点点爱心❤和收藏⭐，你的支持就是对我创作最好的动力，感谢！
