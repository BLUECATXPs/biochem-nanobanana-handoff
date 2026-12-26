# 生物化学期末复习页 · 剩余 17 张 Nano Banana 配图提示词与交接清单

> **背景**：`生物化学期末复习.html` 共有 7 章 26 个考点，其中 **13 个考点**（第 1 章 4/4、第 2 章 3/3，以及 `ch3-4`、`ch3-5`、`ch5-4`、`ch6-2`、`ch7-4`、`ch8-1`）已完成并上线。  
> 本文档包含剩余 **13 个缺失考点** + **4 个高难重点加配图**（共 **17 张**）的完整 Nano Banana 生图提示词、目标文件名、图注及注入规则。

---

## 一、统一视觉规范（所有 17 张图必须严格统一）

- **画幅**：`16:9` 横版（最终压为 `1344×756` JPEG，质量 86，单张约 100–150 KB）
- **风格**：现代大学《生物化学》经典教材插画风（Lehninger Principles of Biochemistry + 极简暖纸手绘风）
- **配色**：
  - 暖纸底色：`#FAF9F6`
  - 深青主色：`#2a6f68`
  - 灰蓝辅色：`#2f5d8a`
  - 暖赤陶红（高亮重点/抑制/限速酶）：`#b84a27`
  - 柔琥珀黄：`#c58a2b`
- **文字与准确度**：全部使用清晰锐利的简体中文 + 标准化学/生化符号，无水印、无乱码、无化学价键错误。
- **保存路径**：
  - 本地源码目录：`biochem-img/<文件名>`
  - 线上路径：`/fuxi/biochem/img/<文件名>`（服务器 `/var/www/fuxi/biochem/img/`）

---

## 二、剩余 17 张配图完整清单与提示词

### 1. `ch3-1` → `ch3_1_amino_acids.jpg`（第三章 · 20 种氨基酸分类与 8 种必需氨基酸）
- **插入位置**：`<article id="kp-ch3-1">` 内 `<div class="ex-box">` 之前
- **图注**：`图 3-1 · 20 种常见氨基酸极性分类、特殊明星氨基酸（Gly/Pro/Cys）与 8 种必需氨基酸口诀速记`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook infographic illustration (16:9 wide landscape).
Subject: Classification of the 20 Standard Amino Acids & Key Special Amino Acids (Chapter 3 ch3-1).
Layout: Clean 3-column visual classification card on warm cream paper (#FAF9F6) inspired by Lehninger Principles of Biochemistry:
- Column 1 ("非极性疏水"): Lists Gly, Ala, Val, Leu, Ile, Met, Phe, Trp, Pro. Include clean conceptual badges (do NOT draw buggy mini skeletal formulas): "Gly 唯一无手性碳（R = -H）" and "Pro 环状亚氨基酸（破坏 α-螺旋）".
- Column 2 ("极性不带电"): Lists Ser, Thr, Cys, Tyr, Asn, Gln. Highlight badge: "Cys 含巯基 -SH → 两分子氧化成二硫键 (-S-S-) 稳定三级结构" and "Trp / Tyr / Phe 含芳香环（280 nm 吸收）".
- Column 3 ("带电氨基酸"): Top terracotta box "酸性带负电：Asp (天冬氨酸), Glu (谷氨酸)" and bottom teal box "碱性带正电：Lys (赖氨酸), Arg (精氨酸), His (组氨酸)".
- Bottom serene banner: "8 种人体必需氨基酸口诀「借一两本淡色书来」：Val · Ile · Leu · Phe · Met · Trp · Thr · Lys".
Style: Minimalist warm-paper scientific textbook art (#FAF9F6 background), muted deep teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), crisp legible Simplified Chinese labels, generous whitespace, zero clutter, no watermarks.
```

---

### 2. `ch3-2` → `ch3_2_pi_charge.jpg`（第三章 · 等电点 pI 解离与带电规律）
- **插入位置**：`<article id="kp-ch3-2">` 内 `<div class="ex-box">` 之前
- **图注**：`图 3-2 · 氨基酸在不同 pH 下的解离形态、等电点（pI）净电荷为零与电泳迁移规律`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook diagram (16:9 wide landscape).
Subject: Isoelectric Point (pI) — Amino Acid Ionization Equilibrium & Net Charge Shift vs pH (Chapter 3 ch3-2).
Layout: Clean left-to-right pH ionization progression on warm cream paper (#FAF9F6):
- Three crisp chemical ionic forms of an amino acid connected by reversible H⁺ arrows along a horizontal pH scale from acidic (left) to basic (right):
  1. Left ("酸性环境 pH < pI"): Cation form (+H₃N–CH(R)–COOH), badge "带正电荷 (+1) · 电泳向负极".
  2. Center ("等电点 pH = pI"): Zwitterion form (+H₃N–CH(R)–COO⁻) highlighted in a serene teal circle, badge "两性离子（净电荷 0）· 溶解度最低 · 电泳不动".
  3. Right ("碱性环境 pH > pI"): Anion form (H₂N–CH(R)–COO⁻), badge "带负电荷 (-1) · 电泳向正极".
- Bottom clean formula bar: "pI 计算通则（取两性离子两侧 pK 平均）：中性 pI=(pK₁+pK₂)/2 ｜ 酸性取两小 ｜ 碱性取两大".
Style: Clean Lehninger textbook diagram on warm cream paper (#FAF9F6), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), razor-sharp Simplified Chinese labels, zero clutter, no watermarks.
```

---

### 3. `ch3-3` → `ch3_3_biuret_uv.jpg`（第三章 · 280 nm 紫外吸收与茚三酮/双缩脲显色）
- **插入位置**：`<article id="kp-ch3-3">` 内 `<div class="ex-box">` 之前
- **图注**：`图 3-3 · 芳香氨基酸 280 nm 特征紫外吸收光谱 + 茚三酮与双缩脲实验试管对比（二肽双缩脲阴性！）`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook illustration (16:9 wide landscape).
Subject: UV 280 nm Absorption of Aromatic Amino Acids & Ninhydrin vs Biuret Color Reactions (Chapter 3 ch3-3).
Layout: Two balanced visual panels on warm cream paper (#FAF9F6):
- Left panel titled "280 nm 紫外特征吸收（测蛋白浓度）": Clean UV absorption spectrum graph with wavelength (240–300 nm) on x-axis showing prominent peak at 280 nm for "色氨酸 Trp（最强）", medium peak for "酪氨酸 Tyr", small peak for "苯丙氨酸 Phe".
- Right panel titled "茚三酮反应 vs 双缩脲反应（实验鉴别）": Clean laboratory test tubes side by side:
  - "茚三酮（测游离 α-氨基）": Blue-purple tube ("一般氨基酸显蓝紫色") + yellow tube ("脯氨酸 Pro 显黄色").
  - "双缩脲（碱性 Cu²⁺，需 ≥2 个肽键）": Clear sky-blue tube ("游离氨基酸 / 二肽 → 阴性！") vs purple-red tube ("三肽及蛋白质 → 紫红色阳性").
Style: Serene warm-paper scientific textbook illustration (#FAF9F6 background), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), crisp legible Simplified Chinese labels, no watermarks.
```

---

### 4. `ch3-5`（加配重难点图 2）→ `ch3_5_peptide_plane.jpg`（第三章 · 刚性酰胺平面与 φ/ψ 二面角）
- **插入位置**：`<article id="kp-ch3-5">` 内现有 `ch3_protein.jpg` 之前
- **图注**：`图 3-5 · 刚性酰胺平面（6 原子共面、C—N 部分双键反式构型）与可自由旋转的 φ / ψ 二面角`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook diagram (16:9 wide landscape).
Subject: Rigid Planar Peptide Unit (刚性酰胺平面) & Rotatable φ / ψ Dihedral Angles (Chapter 3 ch3-5 Deep Dive).
Layout: Clean 3D Lehninger-style molecular schematic on warm cream paper (#FAF9F6):
- Shows two adjacent flat shaded translucent teal rectangles ("刚性酰胺平面 / 肽单元") joined at a central tetrahedral Cα atom (with side chain R and H).
- Inside each flat plane, clearly draw the 6 coplanar atoms in trans configuration: Cα₁ — C(=O) — N(H) — Cα₂, highlighting the C–N bond in terracotta ("肽键 C—N 具部分双键性质，键长 0.132 nm，不能自由旋转，呈反式构型").
- Show curved amber rotation arrows around the N–Cα bond labeled "φ 角（可自由旋转）" and around the Cα–C bond labeled "ψ 角（可自由旋转）".
- Bottom summary caption: "蛋白质主链折叠本质：刚性肽平面绕 Cα 两侧的 φ、ψ 单键旋转排布".
Style: Minimalist warm-paper Lehninger textbook art (#FAF9F6 background), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), soft amber (#c58a2b), razor-sharp Simplified Chinese labels, zero clutter, no watermarks.
```

---

### 5. `ch5-1` → `ch5_1_reg_enzymes.jpg`（第五章 · 米氏酶、别构酶、同工酶、共价调节酶）
- **插入位置**：`<article id="kp-ch5-1">` 内 `<div class="ex-box">` 之前
- **图注**：`图 5-1 · 四大核心酶学概念对比：米氏酶双曲线、别构酶 S 型曲线、同工酶（LDH₁–LDH₅）与共价调节酶磷酸化开关`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook illustration (16:9 wide landscape).
Subject: Four Key Regulatory Enzyme Concepts — Michaelis Enzyme, Allosteric Enzyme, Isozyme (LDH), and Covalent Modification Enzyme (Chapter 5 ch5-1).
Layout: Clean 2x2 four-quadrant scientific textbook grid on warm cream paper (#FAF9F6):
- Top-Left ("米氏酶 vs 别构酶曲线"): Clean graph contrasting teal hyperbolic curve ("米氏酶 · 双曲线") and terracotta S-shaped curve ("别构酶 · 多亚基 S 型曲线，如 PFK-1").
- Top-Right ("别构酶结构特点"): Multi-subunit enzyme showing separate "活性中心（结合底物）" and "别构中心（结合激活/抑制剂）".
- Bottom-Left ("同工酶 · 以乳酸脱氢酶 LDH 为例"): Shows 5 tetramer combinations made of teal H and slate M spheres: "LDH₁ (H₄ 心肌为主)" through "LDH₅ (M₄ 骨骼肌/肝)", labeled "催化同反应、结构性质不同".
- Bottom-Right ("共价调节酶 · 可逆磷酸化开关"): Shows reversible cycle between inactive enzyme ("无活性 b 型") + ATP (蛋白激酶) ⇌ phosphorylated active enzyme ("有活性 a 型 -P", 蛋白磷酸酶去磷酸化), labeled "可逆修饰 · 级联放大".
Style: Minimalist warm-paper Lehninger style (#FAF9F6 background), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), crisp legible Simplified Chinese labels, no clutter, no watermarks.
```

---

### 6. `ch5-2` → `ch5_2_kinetics.jpg`（第五章 · 米氏方程双曲线 & Lineweaver-Burk 双倒数图）
- **插入位置**：`<article id="kp-ch5-2">` 内 `<div class="ex-box">` 之前
- **图注**：`图 5-2 · 米氏方程双曲线（v–[S]）与 Lineweaver-Burk 双倒数直线（纵截距 1/Vmax、横截距 −1/Km）`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook diagram (16:9 wide landscape).
Subject: Michaelis-Menten Hyperbola & Lineweaver-Burk Double Reciprocal Plot (Chapter 5 ch5-2).
Layout: Two crystal-clear side-by-side scientific graphs on warm cream paper (#FAF9F6):
- Left graph ("米氏方程双曲线 v 对 [S]"): Smooth teal curve starting from origin approaching horizontal red dashed asymptote labeled "Vmax". Dashed guidelines from half height "½ Vmax" on y-axis to curve and down to "Km" on x-axis. Callout: "v = Vmax·[S] / (Km + [S])".
- Right graph ("Lineweaver-Burk 双倒数直线 1/v 对 1/[S]"): Clean Cartesian axes with negative x-axis extending left. Straight teal line crossing negative x-axis at red dot labeled "横截距 = −1/Km", crossing positive y-axis at green dot labeled "纵截距 = 1/Vmax", and slope annotation "斜率 = Km / Vmax".
Style: Ultra-clean modern university biochemistry textbook figure on warm cream paper (#FAF9F6), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), razor-sharp axis markings and legible Simplified Chinese labels, balanced whitespace, no watermarks.
```

---

### 7. `ch5-3` → `ch5_3_km_affinity.jpg`（第五章 · Km 亲和力、酶浓度与特异性常数）
- **插入位置**：`<article id="kp-ch5-3">` 内 `<div class="ex-box">` 之前
- **图注**：`图 5-3 · Km 越小亲和力越高 + 酶浓度加倍时 Vmax 翻倍而 Km 保持不变`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook diagram (16:9 wide landscape).
Subject: Km Affinity Comparison & Effect of Doubling Enzyme Concentration [E] (Chapter 5 ch5-3).
Layout: Two clean side-by-side scientific graphs on warm cream paper (#FAF9F6):
- Left graph ("Km 越小 → 对底物亲和力越高"): Two hyperbolic curves approaching the same Vmax: Steep teal curve ("底物 A：Km₁ 小，低浓度即达 ½Vmax → 亲和力高") vs gentle terracotta curve ("底物 B：Km₂ 大，需高浓度才达 ½Vmax → 亲和力低").
- Right graph ("酶浓度 [E] 加倍对 Vmax 与 Km 的影响"): Two curves on v vs [S]: Lower slate curve ("1× [E]：Vmax") and upper teal curve twice as tall ("2× [E]：2·Vmax"), both reaching half-maximum at the EXACT SAME vertical dashed line labeled "Km 不变！（Km 与酶浓度无关）".
- Bottom clean callout: "判断最适天然底物的黄金指标：特异性常数 kcat / Km 越大，催化效率越高".
Style: Minimalist warm-paper Lehninger textbook figure (#FAF9F6 background), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), crisp Simplified Chinese labels, no watermarks.
```

---

### 8. `ch5-4`（加配重难点图 2）→ `ch5_4_lb_plots.jpg`（第五章 · 三大可逆抑制双倒数三联看图秘籍）
- **插入位置**：`<article id="kp-ch5-4">` 内现有 `ch5_enzyme.jpg` 之后、`<div class="ex-box">` 之前
- **图注**：`图 5-5 · 三大可逆抑制 Lineweaver-Burk 双倒数图谱对比（考场看图秒杀：竞交纵轴、非交横轴、反平行线）`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook diagram (16:9 wide landscape).
Subject: Lineweaver-Burk Double Reciprocal Plots for Three Reversible Enzyme Inhibitions (Chapter 5 ch5-4 Companion Graph).
Layout: Three crisp equal side-by-side Cartesian coordinate plots (1/v vs 1/[S], with negative x-axis) on warm cream paper (#FAF9F6), each showing teal line ("无抑制剂") and terracotta line ("+ 抑制剂 I"):
- Left plot ("① 竞争性抑制 · 交于纵轴"): Two lines intersect cleanly on the positive y-axis (green dot at 1/Vmax). "+I" line is steeper and hits x-axis closer to origin. Footer: "Km ↑ · Vmax 不变（提高 [S] 可解除）".
- Center plot ("② 非竞争性抑制 · 交于横轴"): Two lines intersect cleanly on the negative x-axis (green dot at −1/Km). "+I" line is steeper with higher y-intercept. Footer: "Km 不变 · Vmax ↓（提高 [S] 不能解除）".
- Right plot ("③ 反竞争性抑制 · 平行线"): Two strictly parallel lines with identical slope; "+I" line shifted upward and leftward. Footer: "Km ↓ · Vmax ↓（斜率 Km/Vmax 不变）".
Style: Ultra-clean modern biochemistry textbook figure on warm cream paper (#FAF9F6), muted teal (#2a6f68), warm terracotta (#b84a27), razor-sharp axes and Simplified Chinese labels, zero clutter, no watermarks.
```

---

### 9. `ch5-5` → `ch5_5_zymogen.jpg`（第五章 · 酶原激活的本质与生理意义）
- **插入位置**：`<article id="kp-ch5-5">` 内 `<div class="ex-box">` 之前
- **图注**：`图 5-6 · 胰蛋白酶原不可逆有限水解激活过程与级联激活示意图（防胰腺自体消化）`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook illustration (16:9 wide landscape).
Subject: Zymogen Activation Mechanism — Trypsinogen to Active Trypsin Cascade (Chapter 5 ch5-5).
Layout: Clean left-to-right biological mechanism flow on warm cream paper (#FAF9F6):
- Left: Smooth stylized 3D slate-blue inactive zymogen "胰蛋白酶原（无活性，活性中心未形成/被遮盖）" with a visible N-terminal 6-amino-acid tail labeled "N 端 6 肽".
- Center arrow: Terracotta scissors icon labeled "肠激酶（十二指肠）· 不可逆有限水解，切去 N 端 6 肽".
- Middle-Right: Conformation rearranges into active teal enzyme "胰蛋白酶（活性中心形成并暴露！）" with glowing open catalytic pocket.
- Far-Right branching cascade arrows from active Trypsin: "自身催化激活更多胰蛋白酶原" + "激活糜蛋白酶原、弹性蛋白酶原、羧肽酶原".
- Bottom clean callout bar: "生理意义：① 保护胰腺免遭自体消化；② 作为储存形式按需在特定部位快速激活".
Style: Clean Lehninger textbook illustration on warm cream paper (#FAF9F6), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), sharp legible Simplified Chinese labels, no watermarks.
```

---

### 10. `ch6-1` → `ch6_1_water_vitamins.jpg`（第六章 · 水溶性 B 族维生素 + Vit C 辅酶功能总览）
- **插入位置**：`<article id="kp-ch6-1">` 内 `<div class="ex-box">` 之前
- **图注**：`图 6-1 · 水溶性维生素（B 族 + Vit C）活性辅酶、搬运基团与典型缺乏症速记总览`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook infographic (16:9 wide landscape).
Subject: Water-Soluble Vitamins (B-Complex & Vitamin C) — Active Coenzymes, Transferred Groups & Deficiency Diseases (Chapter 6 ch6-1).
Layout: Clean 2x4 eight-card serene editorial grid on warm cream paper (#FAF9F6), top row subtly badged "PDH 辅酶成员" in terracotta:
- Row 1:
  1. "Vit B₁ (硫胺素) → TPP" | "α-酮酸脱羧" | "缺：脚气病"
  2. "Vit B₂ (核黄素) → FMN / FAD" | "递氢体" | "缺：口角炎、唇炎"
  3. "Vit PP (B₃ 烟酰胺) → NAD⁺ / NADP⁺" | "递氢主力" | "缺：癞皮病 (3D)"
  4. "Vit B₅ (泛酸) → CoA-SH / ACP" | "传递酰基" | "加硫辛酸=PDH五辅酶"
- Row 2:
  5. "Vit B₆ (吡哆素) → PLP" | "氨基酸转氨、脱羧" | "不含于 PDH"
  6. "生物素 (Vit B₇/H)" | "羧化酶辅基（固定 CO₂）" | "丙酮酸/乙酰CoA羧化"
  7. "叶酸 (B₉) + B₁₂ (含Co)" | "四氢叶酸转运一碳单位" | "缺：巨幼红细胞性贫血"
  8. "Vit C (抗坏血酸)" | "水溶性抗氧化 · 胶原羟化" | "缺：坏血病（牙龈出血）"
Style: Minimalist warm-paper Lehninger editorial infographic (#FAF9F6 background), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), crisp Simplified Chinese typography, generous padding, no watermarks.
```

---

### 11. `ch7-1` → `ch7_1_emp.jpg`（第七章 · 糖酵解 EMP 胞液 10 步两阶段流程图）
- **插入位置**：`<article id="kp-ch7-1">` 内 `<div class="ex-box">` 之前
- **图注**：`图 7-1 · 糖酵解（EMP 胞液 10 步）两阶段全景：准备耗能期（−2 ATP）→ 回报产能期（+4 ATP、+2 NADH），标红 3 个不可逆限速酶`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook pathway diagram (16:9 wide landscape).
Subject: Glycolysis (EMP Pathway in Cytosol) — Two Phases, 3 Irreversible Enzymes & Energy Yield (Chapter 7 ch7-1).
Layout: Clean two-column left-to-right metabolic flowchart on warm cream paper (#FAF9F6):
- Left column ("第一阶段：准备耗能期 · 耗 2 ATP", soft amber tint):
  葡萄糖 (6C) → [terracotta badge: "① 己糖激酶 HK (−1 ATP) ★不可逆"] → G-6-P → F-6-P → [bold terracotta badge: "③ PFK-1 (−1 ATP) ★最核心限速酶"] → F-1,6-BP → 裂解异构 → 2 × 3-磷酸甘油醛 (3C).
- Arrow connecting bottom-left to top-right: "进入回报期（以下均 ×2 倍计）".
- Right column ("第二阶段：回报产能期 · 产 4 ATP + 2 NADH", soft teal tint):
  2 × 3-磷酸甘油醛 → [teal badge: "⑥ 唯一脱氢：+2 NADH"] → 2 × 1,3-BPG → [green badge: "⑦ 底物磷酸化：+2 ATP"] → 2 × PEP → [terracotta badge: "⑩ 丙酮酸激酶 PK (+2 ATP) ★不可逆"] → 2 × 丙酮酸 (3C).
- Bottom summary strip: "场所：细胞质 ｜ 无氧净产 2 ATP（糖原起点净 3 ATP）｜ 有氧彻底氧化净产 30–32 ATP".
Style: Clean modern Lehninger textbook diagram on warm cream paper (#FAF9F6), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), soft amber (#c58a2b), razor-sharp Simplified Chinese labels, zero clutter, no watermarks.
```

---

### 12. `ch7-1`（加配重难点图 2）→ `ch7_1_pfk1_reg.jpg`（第七章 · PFK-1 变构调控油门与刹车图）
- **插入位置**：`<article id="kp-ch7-1">` 内 `ch7_1_emp.jpg` 之后、`<div class="ex-box">` 之前
- **图注**：`图 7-2 · 糖酵解最核心限速酶 PFK-1 的变构调控机制（低能信号激活 vs 高能信号抑制）`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook illustration (16:9 wide landscape).
Subject: Allosteric Regulation of Phosphofructokinase-1 (PFK-1) — The Master Pacemaker of Glycolysis (Chapter 7 ch7-1 Deep Dive).
Layout: Clean centered molecular regulation diagram on warm cream paper (#FAF9F6):
- Center: Large stylized 3D multi-subunit enzyme labeled "PFK-1（磷酸果糖激酶-1 · 糖酵解核心限速酶）", catalyzing vertical reaction "6-磷酸果糖 (F-6-P) + ATP → 1,6-二磷酸果糖 (F-1,6-BP) + ADP".
- Left side (teal positive "+" activation arrows, titled "能量不足 · 踩油门激活 (+)"):
  - Prominent pill: "果糖-2,6-二磷酸 (F-2,6-BP) ★最强变构激活剂"
  - Secondary pills: "AMP ↑" and "ADP ↑"
- Right side (terracotta negative "−" inhibition T-bars, titled "能量充足 · 踩刹车抑制 (−)"):
  - Prominent pills: "高浓度 ATP ↑（既是底物又是抑制剂）" and "柠檬酸 ↑（来自 TCA 反馈抑制）"
- Bottom calm note: "糖酵解与三羧酸循环协同调控：细胞缺能加速产 ATP，富能及时减速防浪费".
Style: Serene warm-paper Lehninger textbook art (#FAF9F6 background), muted teal (#2a6f68), warm terracotta (#b84a27), slate blue (#2f5d8a), crisp legible Simplified Chinese labels, no watermarks.
```

---

### 13. `ch7-2` → `ch7_2_cori_cycle.jpg`（第七章 · 丙酮酸无氧去向、NAD+ 再生与 Cori 乳酸循环）
- **插入位置**：`<article id="kp-ch7-2">` 内 `<div class="ex-box">` 之前
- **图注**：`图 7-3 · 骨骼肌无氧乳酸发酵（LDH 再生 NAD⁺ 维持 EMP）与肝-肌乳酸循环（Cori 循环）器官联动图`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook illustration (16:9 wide landscape).
Subject: Anaerobic Pyruvate Fate (NAD⁺ Regeneration) & The Cori Cycle between Skeletal Muscle and Liver (Chapter 7 ch7-2).
Layout: Clean organ-coupled metabolic cycle illustration on warm cream paper (#FAF9F6):
- Left organ card ("剧烈运动骨骼肌 / 红细胞"): Shows "葡萄糖 → (EMP 第6步耗 NAD⁺ 产 NADH) → 丙酮酸 → (LDH 耗 NADH 再生 NAD⁺!) → 乳酸", with a crisp curved loop highlighting "核心意义：再生胞液 NAD⁺，维持糖酵解不断档（净产 2 ATP）".
- Center vertical strip ("血液循环运输"): Top arrow flowing right→left carrying "葡萄糖（供肌再利用）"; bottom arrow flowing left→right carrying "乳酸（防乳酸性酸中毒）".
- Right organ card ("肝脏 Liver"): Shows "乳酸 → (LDH) → 丙酮酸 → (糖异生，耗 6 ATP) → 葡萄糖".
- Small neat bottom-left note: "酵母菌含丙酮酸脱羧酶 (需 TPP)：丙酮酸 → 乙醛 + CO₂ → 乙醇（动物缺此酶）".
Style: Lehninger textbook medical-biochemistry art on warm cream paper (#FAF9F6), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), soft amber (#c58a2b), crisp Simplified Chinese labels, no watermarks.
```

---

### 14. `ch7-3` → `ch7_3_pdh_complex.jpg`（第七章 · PDH 复合体三酶五辅酶「1 2 3 5 硫」）
- **插入位置**：`<article id="kp-ch7-3">` 内 `<div class="ex-box">` 之前
- **图注**：`图 7-4 · 丙酮酸脱氢酶复合体（PDH，线粒体基质）E₁/E₂/E₃ 三酶与「1-2-3-5-硫」五种辅助因子接力机制`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook diagram (16:9 wide landscape).
Subject: Pyruvate Dehydrogenase Complex (PDH) — 3 Enzymes (E₁, E₂, E₃) & 5 Coenzymes Relay (Chapter 7 ch7-3).
Layout: Clean left-to-right 3-enzyme molecular relay diagram on warm cream paper (#FAF9F6):
- Three connected stylized 3D enzyme subunits in a row inside "线粒体基质（不可逆枢纽反应）":
  1. Left enzyme "E₁ 丙酮酸脱氢酶" (terracotta badge: "辅酶① TPP · 来自 Vit B₁"): Input "丙酮酸 (3C)" → releases "CO₂ ↑", forms羟乙基-TPP.
  2. Center enzyme "E₂ 二氢硫辛酰转乙酰基酶" (amber badge: "辅基② 硫辛酸（摇摆长臂）" + "辅酶③ CoA-SH · 来自 Vit B₅"): Transfers acetyl group to CoA-SH → outputs bold teal pill "乙酰 CoA (2C) → 进 TCA".
  3. Right enzyme "E₃ 二氢硫辛酰脱氢酶" (slate/teal badges: "辅基④ FAD · 来自 Vit B₂" → "辅酶⑤ NAD⁺ · 来自 Vit PP/B₃"): Re-oxidizes lipoamide → outputs bold teal pill "NADH + H⁺".
- Bottom clean mnemonic ribbon: "PDH 5 辅酶必背口诀「1 2 3 5 硫」：B₁(TPP) · B₂(FAD) · B₃(NAD⁺) · B₅(CoA) · 硫辛酸（α-酮戊二酸脱氢酶系完全相同！）".
Style: Clean Lehninger textbook molecular art on warm cream paper (#FAF9F6), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), soft amber (#c58a2b), crisp Simplified Chinese labels, no watermarks.
```

---

### 15. `ch7-4`（加配重难点图 2）→ `ch7_4_tca_wheel.jpg`（第七章 · TCA 循环 8 步标准环形反应图）
- **插入位置**：`<article id="kp-ch7-4">` 内现有 `ch7_metabolism.jpg` 之后、`<div class="ex-box">` 之前
- **图注**：`图 7-6 · 三羧酸循环（TCA）8 步标准环形图：3 个不可逆限速酶、2 次脱羧、4 次脱氢（第 6 步唯一内膜产 FADH₂）与第 5 步产 GTP`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook circular pathway diagram (16:9 wide landscape).
Subject: The Citric Acid Cycle (TCA Cycle) — All 8 Steps, 3 Irreversible Enzymes, 4 Dehydrogenations, 2 Decarboxylations & 1 GTP (Chapter 7 ch7-4 Deep Dive).
Layout: Crisp circular clockwise pathway wheel on warm cream paper (#FAF9F6):
- Top entry: "乙酰 CoA (2C)" merges with "草酰乙酸 (4C)" via terracotta badge "★① 柠檬酸合酶（不可逆）" → "柠檬酸 (6C)".
- Clockwise 8 nodes around a clean ring:
  1. "柠檬酸 (6C)" → ② 顺乌头酸酶 →
  2. "异柠檬酸 (6C)" → [terracotta badge: "★③ 异柠檬酸脱氢酶（最核心限速酶）· +NADH · 放 CO₂"] →
  3. "α-酮戊二酸 (5C)" → [terracotta badge: "★④ α-KGDH（不可逆）· +NADH · 放 CO₂"] →
  4. "琥珀酰 CoA (4C)" → [green badge: "⑤ 底物水平磷酸化 · +1 GTP (ATP)"] →
  5. "琥珀酸 (4C)" → [amber badge: "⑥ 琥珀酸脱氢酶（唯一在线粒体内膜！）· 唯一产 +1 FADH₂"] →
  6. "延胡索酸 (4C)" → ⑦ +H₂O →
  7. "苹果酸 (4C)" → [teal badge: "⑧ 苹果酸脱氢酶 · +NADH"] →
  8. "草酰乙酸 (4C)" (regenerated, not consumed!).
- Center circle summary: "1 圈 TCA 产出：3 NADH + 1 FADH₂ + 1 GTP + 2 CO₂ = 10 ATP（旧标准 12 ATP）".
Style: Ultra-clean Lehninger textbook diagram on warm cream paper (#FAF9F6), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), soft amber (#c58a2b), razor-sharp legible Simplified Chinese labels, no watermarks.
```

---

### 16. `ch8-2` → `ch8_2_glycerol.jpg`（第八章 · 甘油彻底氧化分解与 ATP 产能全路径）
- **插入位置**：`<article id="kp-ch8-2">` 内 `<div class="ex-box">` 之前
- **图注**：`图 8-2 · 甘油彻底氧化全路径（脂肪细胞缺甘油激酶 → 入血至肝肾 → 汇入 EMP/PDH/TCA = 新 18.5/16.5 ATP，旧 22/20 ATP）`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook metabolic pathway diagram (16:9 wide landscape).
Subject: Complete Oxidation of Glycerol & ATP Yield Accounting (Chapter 8 ch8-2).
Layout: Clean left-to-right flow across tissues/compartments on warm cream paper (#FAF9F6):
- Left box ("脂肪细胞"): "脂肪动员释放甘油（因缺乏甘油激酶，不能就地利用）" → arrow ("经血液运往肝脏/肾脏").
- Center box ("肝细胞胞液"):
  "甘油 (3C)" → [terracotta badge: "甘油激酶 · −1 ATP"] → "3-磷酸甘油" → [teal badge: "3-磷酸甘油脱氢酶 · +1 胞液 NADH"] → "磷酸二羟丙酮 (DHAP)" ⇌ "3-磷酸甘油醛" → [teal badge: "EMP 下半段 · +1 胞液 NADH, +2 ATP"] → "1 丙酮酸 (3C)".
- Right box ("线粒体基质"):
  "1 丙酮酸" → "PDH (+1 NADH)" → "1 乙酰 CoA" → "TCA (+3 NADH, +1 FADH₂, +1 GTP)".
- Bottom crisp accounting bar: "总账：底物水平净 +2 ATP + 2 胞液 NADH + 4 线粒体 NADH + 1 FADH₂ ｜ 新标准：18.5（或 16.5）ATP ｜ 旧标准：22（或 20）ATP".
Style: Clean modern Lehninger textbook diagram on warm cream paper (#FAF9F6), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), crisp legible Simplified Chinese labels, zero clutter, no watermarks.
```

---

### 17. `ch8-3` → `ch8_3_beta_atp.jpg`（第八章 · β-氧化 4 步螺旋与软脂酸/硬脂酸/三脂酰甘油产能万能速算）
- **插入位置**：`<article id="kp-ch8-3">` 内 `<div class="ex-box">` 之前
- **图注**：`图 8-3 · 2n 碳饱和偶数脂肪酸 β-氧化 4 步循环与产能万能公式（软脂酸 C₁₆ = 106/129 ATP，硬脂酸 C₁₈ = 120/146 ATP）`
- **Nano Banana 提示词**：
```text
Generate a clean, publication-grade university biochemistry textbook infographic diagram (16:9 wide landscape).
Subject: Even-Chain Saturated Fatty Acid β-Oxidation 4-Step Spiral & Universal ATP Calculation Guide (Chapter 8 ch8-3).
Layout: Clean two-part horizontal layout on warm cream paper (#FAF9F6):
- Top half ("β-氧化每轮 4 步循环 · 口诀：脱、水、再脱、硫解"): Crisp 4-step pipeline with loop-back arrow:
  1. "① 脱氢 (FAD → +1 FADH₂)" →
  2. "② 加水 (+H₂O)" →
  3. "③ 再脱氢 (NAD⁺ → +1 NADH)" →
  4. "④ 硫解 (+CoA-SH → 切下 1 乙酰 CoA)" → dashed loop back "少 2C 的脂酰 CoA 进入下一轮".
- Bottom half ("2n 碳脂肪酸万能产能速算卡 · 务必减去活化耗 2 ATP！"):
  - Formula highlight: "(n−1) 轮 β-氧化 + n 乙酰 CoA − 2 ATP(活化) ｜ 新标准(2.5/1.5)：14n − 6 ｜ 旧标准(3/2)：17n − 7"
  - Two concrete exam example cards side by side:
    - "软脂酸 C₁₆ (n=8)：7 轮 + 8 乙酰 CoA − 2 → 新 106 ATP / 旧 129 ATP"
    - "硬脂酸 C₁₈ (n=9)：8 轮 + 9 乙酰 CoA − 2 → 新 120 ATP / 旧 146 ATP"
Style: Clean modern Lehninger textbook infographic on warm cream paper (#FAF9F6), muted teal (#2a6f68), slate blue (#2f5d8a), warm terracotta (#b84a27), soft amber (#c58a2b), crisp legible Simplified Chinese labels, zero clutter, no watermarks.
```

---

## 三、集成到网页的 HTML 模板（统一极简样式）

每张生成并审核无误后的图片压为 `1344×756` JPEG，放入 `biochem-img/`（同步复制到 `auto/fuxi-dist/biochem/img/`），并按如下模板插入对应 `<article id="kp-...">` 的 `<div class="ex-box">` 之前：

```html
          <figure class="bio-fig" data-fig="<qid>-img" title="点击放大查看高清配图">
            <img class="bio-img" src="biochem-img/<文件名>" alt="<中文替代文本>" loading="lazy" decoding="async" width="1344" height="756" />
            <figcaption><span><图注></span></figcaption>
          </figure>
```

> 完成后运行 `python auto/fuxi-patch.py`（会自动把 `src="biochem-img/` 改写为 `/fuxi/biochem/img/` 并校验 `bio_imgs` 数量），将新增图片和 `auto/fuxi-dist/biochem/index.html` 上传至服务器 `/var/www/fuxi/biochem/` 即可上线。
