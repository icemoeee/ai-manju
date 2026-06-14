# 分镜 Prompt 模板：对白与口型稳定

用途：把结构化分镜转成视频模型更容易理解的提示词。

## 全局输入

```text
视频比例：
统一视觉风格：
角色一致性描述：
场景资产：
道具资产：
字幕设置：
声音设置：
```

## 单镜头结构

```text
[Shot编号] [时间段]

画面意图：

景别：
镜头运动：
构图：
主体：
动作：
表情：
场景：
光线：
对白 / 旁白：
声音：
负向提示：
```

## 对白绑定规则

谁说话，就把台词明确绑给谁。

```text
角色R01说话，嘴唇自然开合，语气压低，目光看向角色R02。
角色R02不说话，嘴唇闭合，只做轻微呼吸反应。
```

避免：

```text
两人争吵。
大家都很震惊。
角色们说话。
```

## 多人镜头稳定规则

- 同一镜头尽量只让一个人说话。
- 其他角色写清“不开口”“嘴唇闭合”。
- 人物站位使用左 / 右 / 前景 / 中景 / 背景固定。
- 不要让人物互相穿模、融合、交换位置。
- 台词过长就拆成多个镜头。

## Prompt 顺序

```text
shot type,
camera movement,
vertical or horizontal composition,
character identity and consistency,
current action,
facial expression,
location details,
lighting,
mood,
technical quality,
negative constraints.
```

## 常用负向

```text
subtitles, text overlay, watermark, logo, duplicated character, face flicker, lip mismatch, swapped positions, extra limbs, broken anatomy, unstable camera, unreadable UI, random props, inconsistent costume
```

