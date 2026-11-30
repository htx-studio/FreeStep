[简体中文](README.md) | **English**

# **FreeStep**

![FreeStep](Images/FreeStep_open.jpg)

![FreeStep](Images/FreeStep_close.jpg)

Video reference: [为了帮粉丝走路，我们做了这个... ("To help a fan walk, we built this...")](https://www.bilibili.com/video/BV17TEC6AE3Z/) (Chinese)

We hope this model can help you.

---

Finished units will inevitably vary because of differences in manufacturing processes, materials, equipment and assembly methods.

Before putting the device into real use, run repeated, thorough safety and durability tests and make sure it is fully functional and stable.

> Stay safe at all times while adjusting and using the device.

> This is a community translation. If anything here differs from the [Chinese README](README.md), the Chinese version is authoritative. The original part names are kept in the second column so they can be matched against the part names in `Models/FreeStep.step` and used when ordering parts.

## Bill of Materials

| Name | Original name | Qty | Material | Notes |
|------|---------------|-----|----------|-------|
| Upper crossbeam bent tube | 上横梁弯管 | 1 | Aluminum alloy 6061 | Wall thickness 3.5 mm |
| Carbon fiber tube ø10 × 520 | 碳管-ø10-520 | 6 |  | Wall thickness 2 mm |
| Carbon fiber tube ø15 × 560, 3 holes | 碳管ø15-560-3孔 | 2 |  | Wall thickness 2.5 mm |
| Carbon fiber tube ø15 × 560, 5 holes | 碳管ø15-560-5孔 | 2 |  | Wall thickness 2.5 mm |
| Carbon fiber tube 30 × 770, drilled | 碳管-30-770-打孔 | 2 |  | Wall thickness 3 mm |
| Carbon fiber tube ø30 × 555 | 碳管ø30-555 | 1 |  | Wall thickness 3 mm |
| Lower crossbeam connector, right (CAD derived part) | 下横梁连接-衍生-右 | 1 | Aluminum alloy 6061 |  |
| Lower crossbeam connector, left (CAD derived part) | 下横梁连接-衍生-左 | 1 | Aluminum alloy 6061 |  |
| Linear actuator, SXTL model, 200 mm stroke | SXTL(行程200) | 2 |  | SXTL is a common Chinese model code for a compact square-body DC linear actuator (电推杆). The original does not specify voltage, speed or force |
| Side-mount shaft support bracket for ø10 shaft (MISUMI CLTB10) | CLTB10 | 4 |  | Use the aluminum side-mount version: MISUMI CLTAM10, or RCJ07-D10 from Chinese suppliers |
| Support carbon fiber tube cable clip | 支撑碳管线卡 | 2 | ABS |  |
| Support carbon fiber tube cable clip, short | 支撑碳管线卡-短 | 2 | ABS |  |
| Electronics bay crossbeam cable clip | 电器仓横梁线卡 | 2 | ABS |  |
| Motor wiring cover plate | 电机接线盖板 | 2 | ABS |  |
| LED strip mount | 灯带固定 | 1 | Clear SLA (photopolymer) resin |  |
| LED strip mount (mirrored) | 灯带固定（镜像） | 1 | Clear SLA (photopolymer) resin |  |
| Lower crossbeam, front | 下横梁-前 | 1 | ABS | Multi-color print required (yellow, white, blue) |
| Lower crossbeam, front (mirrored) | 下横梁-前(镜像) | 1 | ABS | Multi-color print required (yellow, white, blue) |
| Shaft support riser block | 轴座垫高块 | 4 | ABS |  |
| Wheel plate tube clamp | 板材轮管夹 | 2 | ABS |  |
| Linear shaft support, right, lower | 光轴座-右-下 | 1 | ABS |  |
| Linear shaft support, right, lower (mirrored) | 光轴座-右-下(镜像) | 1 | ABS |  |
| Linear actuator mount tube clamp | 电推杆固定座管夹 | 2 | ABS |  |
| Linear actuator mount tube clamp (mirrored) | 电推杆固定座管夹（镜像） | 2 | ABS |  |
| Lower crossbeam, rear | 下横梁-后 | 1 | ABS | Contains 4 bodies; print each separately, then assemble |
| Lower crossbeam, rear (mirrored) | 下横梁-后(镜像) | 1 | ABS | Contains 4 bodies; print each separately, then assemble |
| Hub motor tube clamp | 轮毂电机管夹 | 2 | ABS |  |
| Crossbeam, front | 横梁-前 | 1 | ABS | Multi-color print required (yellow, red, blue) |
| Crossbeam, front (mirrored) | 横梁-前（镜像） | 1 | ABS | Multi-color print required (yellow, red, blue) |
| Handle | 手柄 | 2 | ABS | Multi-color print required (yellow, blue) |
| Cable routing guard, front | 走线挡板-前 | 1 | ABS |  |
| Cable routing guard, front (mirrored) | 走线挡板-前（镜像） | 1 | ABS |  |
| Crossbeam, rear | 横梁-后 | 1 | ABS |  |
| Crossbeam, rear (mirrored) | 横梁-后（镜像） | 1 | ABS |  |
| Wheel mount plate | 轮座-板材 | 4 | Aluminum alloy 6061 | Requires tapped holes |
| Hub motor plate 1 | 轮毂电机-板材1 | 2 | Aluminum alloy 6061 |  |
| Hub motor plate 2 | 轮毂电机-板材2 | 2 | Aluminum alloy 6061 | Requires tapped holes |
| Wheel axle | 轮轴 | 2 | 316 stainless steel | Requires tapped holes; cut a 10 mm deep external thread on the narrow end |
| Linear actuator mount, carbon fiber plate | 电推杆固定座-碳板 | 3 |  |  |
| Lower slider block | 下滑块 | 4 | Aluminum alloy 6061 | Requires tapped holes |
| LM10UU | LM10UU | 8 |  |  |
| 6-inch rubber wheel | 6寸橡胶轮 | 2 |  | Bore ø8 |
| 7-inch rubber wheel | 7寸橡胶轮 | 4 |  | Bore ø8 |
| 12V 550-size brushed DC motor with gearbox | 12v550电机齿轮箱 | 2 |  |  |
| Wheel adapter | 轮子转接 | 2 | Aluminum alloy 6061 | Make the star-shaped (梅花) socket match the actual motor output shaft |
| Linear bearing housing, upper | 直线轴承座-上 | 4 | Aluminum alloy 6061 | Requires tapped holes |
| Timing belt clamp plate | 同步带压板 | 4 |  | For HTD 3M (3 mm pitch) belt |
| HTD 3M timing belt, 1188 mm pitch length (396 teeth) | 3m-1188同步带 | 2 |  | 3 mm pitch. Belt width is not specified in the original |
| Side panel, left | 侧板-左 | 1 | Carbon fiber |  |
| Side panel, right | 侧板-右 | 1 | Carbon fiber |  |
| Front panel | 前面板 | 1 | Carbon fiber |  |
| Linear shaft support, aluminum assembly, front | 光轴座 铝拼接-前 | 1 | Aluminum alloy 6061 | Made of 8 machined parts; requires tapped holes |
| Linear shaft mount | 光轴固定座 | 1 | Aluminum alloy 6061 | Requires tapped holes |
| Support carbon fiber tube mount | 支撑碳管固定座 | 1 | Aluminum alloy 6061 | Requires tapped holes |
| Linear shaft mount (mirrored) | 光轴固定座（镜像） | 1 | Aluminum alloy 6061 | Requires tapped holes |
| Support carbon fiber tube mount (mirrored) | 支撑碳管固定座（镜像） | 1 | Aluminum alloy 6061 | Requires tapped holes |
| Cable cover | 走线盖板 | 1 | ABS |  |
| Cable cover (mirrored) | 走线盖板（镜像） | 1 | ABS |  |
| Servo mount | 舵机座 | 1 | Aluminum alloy 6061 | Requires tapped holes |
| Servo mount (mirrored) | 舵机座（镜像） | 1 | Aluminum alloy 6061 | Requires tapped holes |
| Feetech ST-3032-C001 (STS3032) serial bus servo | 飞特舵机-ST-3032-C001 | 2 |  | Use with the original metal servo horn. This is a 6 V TTL serial bus servo, not a PWM servo, so it needs a serial bus controller |
| HTD 3M timing pulley, 25 teeth | 3M同步轮-25 | 4 |  | 3 mm pitch. "25" is read as the tooth count |
| Large gear | 大齿轮 | 2 | Carbon fiber | Requires M4 countersunk holes |
| Silicone snap-in sealing hole plug | 硅胶倒扣密封孔塞 | 4 |  | Some may be damaged during installation |
| Lock nut M8 | 防松螺母-M8 | 2 |  |  |
| Lock nut M6 | 防松螺母-M6 | 10 |  |  |
| Lock nut M5 | 防松螺母-M5 | 16 |  |  |
| Lock nut M4 | 防松螺母-M4 | 20 |  |  |
| Custom PTFE (Teflon) saddle washer (curved, seats on a round tube) | 定制特氟龙鸭嘴垫片 | As needed |  | Adjust as needed. The required thickness can vary with machining capability<br>or the tolerances of other parts |
| Hex socket sex bolt / Chicago screw (barrel nut + screw) ø6 × 45 | 内六角-对锁螺丝-ø6x45 | 4 |  |  |
| Dacromet (zinc flake) coated washer M8 | 达克罗垫片-M8 | 10 |  |  |
| Hex socket shoulder bolt ø8 × 20 | 内六角-轴肩-ø8x20 | 4 |  |  |
| Hex socket shoulder bolt ø8 × 35 | 内六角-轴肩-ø8x35 | 4 |  |  |
| Hex socket shoulder bolt ø8 × 40 | 内六角-轴肩-ø8x40 | 2 |  |  |
| Hex socket shoulder bolt ø8 × 45 | 内六角-轴肩-ø8x45 | 2 |  |  |
| Hex socket shoulder bolt ø8 × 60 | 内六角-轴肩-ø8x60 | 2 |  |  |
| Hex socket shoulder bolt ø6 × 16 | 内六角-轴肩-ø6x16 | 4 |  |  |
| Hex socket shoulder bolt ø6 × 20 | 内六角-轴肩-ø6x20 | 6 |  |  |
| Hex socket shoulder bolt ø6 × 22 | 内六角-轴肩-ø6x22 | 2 |  |  |
| Hex socket shoulder bolt ø6 × 25 | 内六角-轴肩-ø6x25 | 4 |  |  |
| Hex socket shoulder bolt ø6 × 40 | 内六角-轴肩-ø6x40 | 4 |  |  |
| Hex socket shoulder bolt ø6 × 55 | 内六角-轴肩-ø6x55 | 4 |  |  |
| Hex socket cap screw M2 × 4 | 内六角-杯头-M2x4 | 8 |  |  |
| Hex socket cap screw M2 × 5 | 内六角-杯头-M2x5 | 20 |  |  |
| Hex socket cap screw M2 × 8 | 内六角-杯头-M2x8 | 16 |  |  |
| Hex socket cap screw M3 × 10 | 内六角-杯头-M3x10 | 20 |  |  |
| Hex socket cap screw M3 × 14 | 内六角-杯头-M3x14 | 8 |  |  |
| Hex socket cap screw M3 × 16 | 内六角-杯头-M3x16 | 16 |  |  |
| Hex socket cap screw M4 × 10 | 内六角-杯头-M4x10 | 8 |  |  |
| Hex socket cap screw M4 × 12 | 内六角-杯头-M4x12 | 20 |  |  |
| Hex socket cap screw M4 × 18 | 内六角-杯头-M4x18 | 8 |  |  |
| Hex socket cap screw M4 × 45 | 内六角-杯头-M4x45 | 16 |  |  |
| Hex socket cap screw M5 × 45 | 内六角-杯头-M5x45 | 10 |  |  |
| Hex socket cap screw M6 × 65 | 内六角-杯头-M6x65 | 10 |  |  |
| Hex socket cap screw M8 × 65 | 内六角-杯头-M8x65 | 10 |  |  |
| Hex socket self-tapping screw, flat end (Type F), M2 × 12 | 内六角-平尾自攻-M2x12 | 10 |  |  |
| Hex socket self-tapping screw, flat end (Type F), M2 × 18 | 内六角-平尾自攻-M2x18 | 10 |  |  |
| Hex socket self-tapping screw, flat end (Type F), M2 × 20 | 内六角-平尾自攻-M2x20 | 10 |  |  |
| Hex socket self-tapping screw, flat end (Type F), M2 × 25 | 内六角-平尾自攻-M2x25 | 8 |  |  |
| Hex socket self-tapping screw, flat end (Type F), M3 × 8 | 内六角-平尾自攻-M3x8 | 8 |  |  |
| Hex socket self-tapping screw, flat end (Type F), M3 × 15 | 内六角-平尾自攻-M3x15 | 8 |  |  |
| Hex socket self-tapping screw, flat end (Type F), M3 × 15 | 内六角-平尾自攻-M3x15 | 8 |  |  |
| Hex socket self-tapping screw, flat end (Type F), M4 × 20 | 内六角-平尾自攻-M4x20 | 8 |  |  |
| Hex socket self-tapping screw, flat end (Type F), M4 × 30 | 内六角-平尾自攻-M4x30 | 10 |  |  |
| Hex socket countersunk screw M4 × 16 | 内六角-沉头-M4x16 | 8 |  |  |

> Apply threadlocker to every screw and threaded joint.

> Threaded holes follow the rules of the 铨洲智造 (Quanzhou) CNC machining service: in the 3D model, a hole that should be tapped is drawn at its tap-drill diameter (for example ø2.5 for M3, ø3.3 for M4, ø4.2 for M5, ø5 for M6, ø6.8 for M8), and the service taps it automatically. If you use a different machine shop, tell them which holes to tap.
