# 资产 Bible 母词模板

用途：从剧本中提取人物、场景、道具，并生成可复用的资产提示词文本。

## 全局质感

```text
World-class feature-film-level CG animation quality,
PBR + NPR hybrid stylized rendering,
OpenPBR-style layered material logic,
path-traced global illumination look,
ACES cinematic color pipeline,
CG animation art direction,
high-end official asset sheet presentation,
not a real-life photograph.
```

## 资产提取流程

1. 读取剧本文本。
2. 建立首次出现索引。
3. 分为人物、场景、道具三类资产。
4. 判断新建、沿用、阶段变体、状态变体。
5. 输出资产表和提示词文本。
6. 不直接生成图片。

## 人物资产模板

```text
资产名：
资产编号：
资产类型：人物
分级：HERO / SUPP / BG
首次出现：
当前阶段：
剧情依据：
原始身份风格：
年龄 / 性别 / 职业 / 阶层：
脸部锚点：
体态锚点：
发型锚点：
服装逻辑：
禁止道具：
EN Prompt：
CN 对照：
Negative Prompt：
```

人物负向：

```text
no props, no handheld object, no detachable props, no phone, no cup, no food, no bag, no weapon, no book, no umbrella, no text, no logo, no watermark, no same-face syndrome, no plastic skin, no broken anatomy
```

## 场景资产模板

```text
资产名：
资产编号：
资产类型：场景
分级：MASTER / SECOND
首次出现：
剧情发生状态：初始空场
时代 / 国家 / 题材：
空间类型：
固定结构：
入口 / 动线：
光线 / 天气：
材质：
可供角色后续行动区域：
禁止出现的剧情结果：
EN Prompt：
CN 对照：
Negative Prompt：
```

场景负向：

```text
no people, no person, no human figure, no silhouette, no hands, no action, no fighting, no dialogue, no text, no logo, no watermark, no real-life photograph, no movie screenshot, no mixed time of day
```

## 道具资产模板

```text
资产名：
资产编号：
资产类型：道具
分级：HERO / REG
首次出现：
戏剧功能：
基础形态：
状态变体：
材质：
颜色：
磨损 / 污渍：
尺寸感：
视角要求：
EN Prompt：
CN 对照：
Negative Prompt：
```

道具负向：

```text
no hand, no person, no scene background, no action, no flat icon, no toy-like prop, no real product photography, no weak material response, no text, no logo, no watermark
```

## 资产索引字段

```text
编号 | 首次出现 | 类型 | 资产名 | 分级 | 是否新建 | 是否变体 | 复用说明
```

