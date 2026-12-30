在此几何与大气密度底座上，云层能量按实际物理机制分为三套精确算法：

1. **相变凝结或蒸发消云式（ $0^\circ\text{C}$ 高空潜热口径）**：对流层厚云凝结与蒸发主要发生在冰点附近，水汽相变潜热统一取 **$0^\circ\text{C}$ 凝结潜热 $L_v(0^\circ\text{C}) = 2{,}501\ \text{kJ/kg}$**（区别于 $100^\circ\text{C}$ 沸腾潜热 $2{,}257\ \text{kJ/kg}$）：

   $\displaystyle E_{\text{凝}} = m_{\text{水}} \times 2.501\times 10^6\ \text{J/kg}$

   以视距 $R = 20\ \text{km}$、厚度 $H = 8\ \text{km}$、含水量 $1\ \text{g/m}^3$ 的标准积雨云为例，体积 $V = 1.0053\times 10^{13}\ \text{m}^3$，总液态水质量 $m_{\text{水}} = 1.0053\times 10^{10}\ \text{kg}$，凝结总能精确为 **$2.51\times 10^{16}\ \text{J}$**。
2. **推散云层动能双式（按流场几何严格二选一）**：吹散圆盘状云海并非把整块云团当作刚体整体平移（刚体平移 $\frac{1}{2}mv^2$ 会严重高估真实动能），必须依据云团内部径向速度分布选用对应的精确积分式（式中 $m = \rho_{\text{均}} V$ 为云盘包含的空气总质量）：
   - **径向清孔散云式（从中心向外彻底推清出半径 $R$ 的圆形晴空洞）**：原来处于半径 $r \in [0, R]$ 的空气微元只需向外推移距离 $R - r$ 即可越过晴空洞边缘，其径向速度随半径线性递减： $v(r) = v_{\text{中心}}\left(1 - \frac{r}{R}\right)$，其中 $v_{\text{中心}} = R / t$ 为中心气团抵达洞缘的最大速度。对圆盘积分得：

     $\displaystyle E_{\text{清孔}} = \int_0^R \frac{1}{2}\left(\frac{2\pi r\thinspace dr}{\pi R^2}\thinspace m\right)v_{\text{中心}}^2\left(1 - \frac{r}{R}\right)^2 = \mathbf{\frac{1}{12}m v_{\text{中心}}^2}$

   - **均匀径向膨胀散云式（云盘按比例均匀向外拉宽扩张）**：距中心 $r$ 处气团速度与半径成正比 $v(r) = v_{\text{边}}\frac{r}{R}$，其中 $v_{\text{边}}$ 为云盘最外缘的扩张速度。对圆盘积分得：

     $\displaystyle E_{\text{膨胀}} = \int_0^R \frac{1}{2}\left(\frac{2\pi r\thinspace dr}{\pi R^2}\thinspace m\right)v_{\text{边}}^2\left(\frac{r}{R}\right)^2 = \mathbf{\frac{1}{4}m v_{\text{边}}^2}$

   以视距 $20\ \text{km}$、 $1\text{–}9\ \text{km}$ 厚 $8\ \text{km}$ 积雨云（ $m = 7.58\times 10^{12}\ \text{kg}$）在 $t = 60\ \text{s}$ 内完成散云（特征速度 $333.3\ \text{m/s}$）为例：**径向清孔散云精确动能为 $7.02\times 10^{16}\ \text{J}$**，**均匀径向膨胀精确动能为 $2.11\times 10^{17}\ \text{J}$**（恰为清孔式的 $3$ 倍，须严格分清下标 $v_{\text{中心}}$ 与 $v_{\text{边}}$ 不可混代）。
3. **对流有效位能（CAPE）**：适用于“凭空唤来强雷暴”却无明确推风速度或相变细节的气象召唤，具体取值取决于大气层结不稳定度；若计算值低于凝结潜热，则改按凝结潜热校核。机制不明时分别核算上述三项，取最稳健的合理下限。

维度归属方面，单纯劈云、散云、造云、变天属于宏观气象影响，一律归入《衡天（第九版）》的**掌控**维度；仅当引发散云的冲击波在地面或目标实体上同步造成可量化机械毁伤时，方计入**破坏**维度。

---

# 第九部分 · 数据源评估与跨学科检索指引

战力物理量化涵盖微观固体断裂至广义相对论致密星的极端跨度。现实学术界与工程界中，**不存在任何单一数据库或网站能够同时权威覆盖全部板块并维持同等精度**。在遇到本数据库未收录的特殊材料、异种行星成分或新型物理机制时，应按以下跨学科路径独立检索一手文献并执行交叉核验。

## 9.1 战力社区二次数据库的理性边界

以 **VS Battles Wiki** 为代表的爱好者众包战力站点，较早尝试将抗剪／抗压强度、相变潜热、像素比例尺、角尺寸法、爆炸与云层公式整合进统一参考框架。其部分图像测量思路经严格筛选与物理纠偏后，已被吸收至《衡天（第九版）》第七部分及本数据库第八部分。然而，众包维基站点的天然局限在于：编辑门槛不一、经验公式常缺乏一手原始文献边界条件核查（例如将核地爆经验式无折算套用于常规爆炸、将高空云层按近地单点空气密度刚体平移估算、将定向能钻探设备耗电当作岩石热力学汽化焓），且社区内部围绕定级口径常年争议不断。因此，社区二次计算页只可作为寻找物理思路的初步线索，**绝不可不经一手文献与独立代码复算即直接当作终局常数采信**。

## 9.2 六大专业领域的一手权威检索路径

为确保新增物理常数具备可复核的硬科学底座，跨学科检索按六大专业领域分流：

1. **脆性岩石破碎与爆破单耗**：检索采矿与岩石力学工程手册、国际岩石力学学会（ISRM）标准与矿物加工学经典教材（重点核查邦德功指数 $W_i$、矿山露天爆破炸药单耗 $\text{kg/m}^3$ 及岩体节理折减系数），严禁将材料抗压强度（ $\text{MPa}$）直接混同为体积破碎比能（ $\text{J/cm}^3$）。
2. **常规与极端材料力学强度**：常规金属与合金优先检索美国材料与试验协会（ASTM）标准、ASM 金属手册及权威工程材料数据库（如 MatWeb 交叉核对原厂规范）；冰体、木材、生物骨与软组织及超硬碳素材料优先检索《自然》《科学》《物理评论快报》及断裂力学专著，同步核查抗压、抗拉、断裂韧性 $K_{IC}$ 与断裂能 $G_{IC}$ 四项指标。
3. **热力学相变与高温变比热**：纯元素、氧化物与无机盐一律以**美国国家标准与技术研究院（NIST）JANAF 热力学标准表**及化学工程手册为准，高温金属与矿物必须对变比热容曲线做全温区积分；多矿物天然岩石结合麻省理工学院（MIT）岩石热力学数据及多产地岩石量热实验数据交叉比对，彻底剥离工业激光／微波钻探中的外部散射与热导损耗。
4. **地球内部结构与天体引力束缚能**：地球径向密度、静压、剪切与体积模量一律依据 Dziewonski 与 Anderson（1981）的**初步参考地球模型（PREM）**；行星、太阳系卫星与恒星物理参数以美国航空航天局（NASA）行星资料表与国际天文学联合会（IAU）标称常数为准；白矮星、中子星等简并致密星必须检索《天体物理学杂志》《物理评论快报》等期刊的真实物态方程与广义相对论结构论文，严禁套用牛顿均匀球公式。
5. **行星撞击成坑与失控温室气候**：撞击成坑标度优先采用 Collins–Melosh–Marcus（2005）及 Housen–Holsapple $\pi$ 标度律文献（《陨石学与行星科学》《伊卡洛斯》）；行星失控温室阈值以《自然》《自然·地球科学》《天文学与天体物理学》发表的三维全球大气环流与逐线辐射传输模型为准，并严格核对地表净吸收通量（OLR）与大气层顶入射通量（ $S_0/4$）两套口径。
6. **军工武器与爆破超压曲线**：爆破超压比例距离优先采用美国国防部统一设施标准（UFC 3-340-02）所采纳的 Kingery–Bulmash（1984）与 Swisdak（1994）常规炸药实测拟合曲线；现役钻地弹、导弹等涉密武器穿深与毁伤数据在开源渠道普遍存在宣传注水与二手混引，须将官方声明、专业防务独立评估（如简氏防务）与公开实战质量／装药参数多方交叉比对，并明示来源分歧。

---

# 附录 · 常用几何快捷常数、一手文献总录与独立版本变更摘要

## 附录 A · 常用几何与物理快捷常数总表

实战核算山川、深坑、沟壑、水域与星体尺寸时，以下经精确验算的几何与物理快捷常数可直接调用。

**表 A-1：常用地物几何快捷常数表**

| 几何对象与模型约定 | 精确公式与快捷常数值 | 适用说明与防错提示 |
| :--- | :--- | :--- |
| **最小标准山峰**（孤立圆锥） | 高 $h = 200\ \text{m}$、坡角 $45^\circ$ （底半径 $R = 200\ \text{m}$）：<br> $V = \frac{1}{3}\pi h^3 = \mathbf{8.378\times 10^6\ \text{m}^3}$ | 缺乏剧情与世界观尺寸线索时的无名孤峰参考下限 |
| **$70^\circ$ 陡峭尖峰圆锥** | 相对同高 $45^\circ$ 标准圆锥的体积比：<br> $\cot^2(70^\circ) \approx \mathbf{0.1325}$ （**13.25%**） | 险峻直插云霄之陡峭剑峰、孤柱山严禁按 $45^\circ$ 宽底山估算 |
| **连绵山脉折合平均厚度** | 覆盖投影面积 $A_{\text{投影}}$、主峰平均高 $h$：<br> $V \approx A_{\text{投影}} \times \mathbf{\dfrac{h}{6}}$ | 三角棱柱截面（ $h/2$）叠加峰脊起伏与山谷空隙折减（约 $1/3$） |
| **抛物面形碗状深坑** | 坑口直径 $D$、坑深 $h$：<br>体积 $V = \mathbf{\dfrac{\pi}{8}D^2 h}$，质心深度 $z_c = \mathbf{\dfrac{h}{3}}$ | 常见爆炸坑与浅中深冲击坑标准几何 |
| **倒圆锥形漏斗深坑** | 坑口直径 $D$、坑深 $h$：<br>体积 $V = \mathbf{\dfrac{\pi}{12}D^2 h}$，质心深度 $z_c = \mathbf{\dfrac{h}{4}}$ | 尖底漏斗坑标准几何（同口径同深度体积为抛物面坑的 $2/3$） |
| **V 型截面长沟／剑痕峡谷** | 沟顶宽 $W$、沟深 $h$、全长 $L$：<br>体积 $V = \mathbf{\dfrac{1}{2}W h L}$，质心深度 $z_c = \mathbf{\dfrac{h}{3}}$ | 剑气、刀芒劈出之长条地裂与峡谷标准几何 |
| **球面大圆最短弧反推星体半径** | 球面上两点沿表面最短测地弧长为 $L$：<br>星体半径下限 **$R \ge \dfrac{L}{\pi}$** | 已知大陆跨度或两地表面直线行程时反推未知古星最小半径（等号仅在两点互为对跖点时取到） |
| **标准液态水柱汽化快捷常数** | 面积 $1\ \text{km}^2$、深 $1\ \text{m}$ 之 $20^\circ\text{C}$ 液态水（ $10^{12}\ \text{cm}^3$）：<br>全汽化总能 $= \mathbf{2.592\times 10^{15}\ \text{J}}$ | 蒸发湖海表层水体快速心算锚点（每 $1\ \text{km}^2\times 1\ \text{m}$ 恰为弱爆城量级的 62%） |

**常用国际标准基础物理与天文常数**：

- 万有引力常数： $G = 6.67430\times 10^{-11}\ \text{m}^3\cdot\text{kg}^{-1}\cdot\text{s}^{-2}$
- 真空光速： $c = 2.99792458\times 10^8\ \text{m/s}$
- 标准重力加速度： $g_0 = 9.80665\ \text{m/s}^2$
- 国际标准 TNT 爆炸热当量： $1\ \text{t TNT} = 4.184\times 10^9\ \text{J}$， $1\ \text{Mt TNT} = 4.184\times 10^{15}\ \text{J}$
- 地球标准参数： $M_\oplus = 5.9722\times 10^{24}\ \text{kg}$， $R_\oplus = 6.371\times 10^6\ \text{m}$， $A_\oplus = 4\pi R_\oplus^2 = 5.1006\times 10^{14}\ \text{m}^2$
- 太阳标准参数： $M_\odot = 1.98847\times 10^{30}\ \text{kg}$， $R_\odot = 6.957\times 10^8\ \text{m}$， $\pi R_\odot^2 = 1.5205\times 10^{18}\ \text{m}^2$，现代太阳常数 $S_0 = 1{,}361\ \text{W/m}^2$

---

## 附录 B · 一手权威文献总录

### B.1 脆性介质破碎、采矿工程与钻地弹参数
- Bond, F. C. (1952). The third theory of comminution. *Transactions of the American Institute of Mining, Metallurgical, and Petroleum Engineers (AIME)*, 193, 484–494.
- Bond, F. C. (1961). Crushing and grinding calculations. *British Chemical Engineering*, 6(6), 378–385; 6(8), 543–548.
- Hustrulid, W. A. (1999). *Blasting Principles for Open Pit Mining*. A. A. Balkema.
- 美国空军（USAF）GBU-57／BLU-127 公开技术通报、简氏防务（Jane's Air-Launched Weapons）独立评估及 2025–2026 公开实战装药质量披露资料交叉核对。

### B.2 材料力学强度、断裂能与地球深度静压模型
- Schulson, E. M., & Duval, P. (2009). *Creep and Fracture of Ice*. Cambridge University Press.
- Comley, K., & Fleck, N. A. (2010). The toughness of adipose tissue: Measurements and physical basis. *Journal of Biomechanics*, 43(9), 1823–1826.
- Lakes, R. S. *Elastic Anisotropy of Bone*（参考人体骨皮质力学数据）.
- ASTM International. *ASTM A48 / A48M: Standard Specification for Gray Iron Castings*; ASM Handbook Vol. 1 & Vol. 2（结构钢、铸锡青铜、钛合金 Ti-6Al-4V 及超高强合金钢规范）.
- Banerjee, A., Bernoulli, D., Zhang, H., et al. (2018). Ultralarge elastic deformation of nanoscale diamond. *Science*, 360(6386), 300–302; Nie, A., et al. (2019). Approaching diamond's theoretical elasticity and strength limits. *Nature Communications*, 10, 5533; Sumiya, H., & Irifune, T. (2007). Hardness and deformation microstructures of nano-polycrystalline diamonds synthesized from various carbons under high pressure and high temperature. *Journal of Materials Research*, 22(8), 2345–2351.
- Lee, C., Wei, X., Kysar, J. W., & Hone, J. (2008). Measurement of the elastic properties and intrinsic strength of monolayer graphene. *Science*, 321(5887), 385–388; Zhang, P., et al. (2014). Fracture toughness of graphene. *Nature Communications*, 5, 3782.
- Horowitz, C. J., & Kadau, K. (2009). Breaking strain of neutron star crust and gravitational waves. *Physical Review Letters*, 102(19), 191102.
- Caplan, M. E., Schneider, A. S., & Horowitz, C. J. (2018). Elasticity of nuclear pasta. *Physical Review Letters*, 121(13), 132701; Caplan, M. E., et al. (2026) 多晶中子星外壳慢应变率屈服修正研究.
- Dziewonski, A. M., & Anderson, D. L. (1981). Preliminary reference Earth model (PREM). *Physics of the Earth and Planetary Interiors*, 25(4), 297–356.

### B.3 热力学相变与岩石量热实验
- Chase, M. W. (1998). *NIST-JANAF Thermochemical Tables* (4th ed.). Journal of Physical and Chemical Reference Data, Monograph 9（铁及标准单质／氧化物变比热积分与相变焓标准值）.
- Wagner, W., & Pruß, A. (2002). The IAPWS formulation 1995 for the thermodynamic properties of ordinary water substance for general and scientific use. *Journal of Physical and Chemical Reference Data*, 31(2), 387–535（水与冰精确相变焓及 $0^\circ\text{C} / 100^\circ\text{C}$ 汽化潜热）.
- Woskov, P. P., et al. 麻省理工学院（MIT）等离子体科学与聚变中心毫米波深孔钻探技术报告（四大岩类热力学焓值与工程钻探输入比能口径辨析）.
- Bacon, R., Russell, R., & Carstens, J. 多产地花岗岩与玄武岩量热实验数据；Melosh, H. J. (2007) 硅酸盐岩石撞击汽化热力学模型.

### B.4 天体引力束缚能、致密星与行星自由振荡
- Woosley, S. E., Kasen, D., Blinnikov, S., & Sorokina, E. (2007). Type Ia supernova light curves. *The Astrophysical Journal*, 662(1), 487–503.
- Lattimer, J. M., & Prakash, M. (2001). Neutron star structure and the equation of state. *The Astrophysical Journal*, 550(1), 426–442.
- Fukugita, M., & Peebles, P. J. E. (2004). The cosmic energy inventory. *The Astrophysical Journal*, 616(2), 643–668; Burrows, A. (1990). Neutrinos from supernova explosions. *Annual Review of Nuclear and Particle Science*, 40, 181–212.
- Dahlen, F. A., & Tromp, J. (1998). *Theoretical Global Seismology*. Princeton University Press（地球自由振荡 ₀S₂、 ₀T₂、 ₀S₀ 三正交基频模态与自引力弹性恢复完整理论）.

### B.5 失控温室与行星气候极限
- Komabayashi, M. (1967). Discrete equilibrium temperatures of a hypothetical planet with the atmosphere and the hydrosphere of one component-two phase system under constant solar radiation. *Journal of the Meteorological Society of Japan*, 45(1), 137–139.
- Ingersoll, A. P. (1969). The runaway greenhouse: A history of water vapor on Venus. *Journal of the Atmospheric Sciences*, 26(6), 1191–1198.
- Goldblatt, C., Robinson, T. D., Zahnle, K. J., & Crisp, D. (2013). Low simulated radiation limit for runaway greenhouse climates. *Nature Geoscience*, 6(8), 661–667.
- Leconte, J., Forget, F., Charnay, B., Wordsworth, R., & Pottier, A. (2013). Increased insolation threshold for runaway greenhouse processes on Earth-like planets. *Nature*, 504(7479), 268–271.
- Turbet, M., Bolmont, E., Chaverot, G., et al. (2021). Day-night cloud asymmetry prevents early oceans on Venus but not on Earth. *Nature*, 598(7880), 276–280; Kopp, G., & Lean, J. L. (2011). A new, lower value of total solar irradiance: Evidence and climate significance. *Geophysical Research Letters*, 38(1), L01706（现代太阳常数 $1{,}361\ \text{W/m}^2$）.

### B.6 撞击成坑、海啸、地震、爆炸超压与标准大气
- Collins, G. S., Melosh, H. J., & Marcus, R. A. (2005). Earth Impact Effects Program: A Web-based computer program for calculating the regional environmental consequences of a meteoroid impact on Earth. *Meteoritics & Planetary Science*, 40(6), 817–840.
- Housen, K. R., & Holsapple, K. A. (2011). Ejecta from impact craters. *Icarus*, 211(1), 856–875.
- Dean, R. G., & Dalrymple, R. A. (1991). *Water Wave Mechanics for Engineers and Scientists*. World Scientific（线性波与布西内斯克孤立波能量公式）.
- Gutenberg, B., & Richter, C. F. (1956). Magnitude and energy of earthquakes. *Annali di Geofisica*, 9(1), 1–15.
