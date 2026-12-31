---
description: The remarkably resourceful owner of the Curatorium of Secrets.
---

import char from '@site/src/data/characters/Nefer.json'
import SkillIcon from '@site/src/components/char/SkillIcon'

# Nefer

<!-- 
Checklist for other pages:
Gauges: docs/resources/compendiums/elemental-gauges.md
Particles: docs/resources/compendiums/elemental-skill-particles.md
Flat damage buffs: docs/combat-mechanics/damage/damage-formula.md
Snapshot/Dynamic: docs/combat-mechanics/snapshot-and-dynamic.md
Proc damage: docs/combat=mechanics/damage/damage-formula#proc-damage-sources
-->

<!-- Remove this warning when adding the basic mechs ticket -->
:::caution
This character has not yet had their findings added to the TCL. Most information will be unavailable.
:::

import Image from '@theme/IdealImage'

<Image img={require('/img/characters/gacha/Nefer.png')} alt="Nefer's gacha art" />
<blockquote>{frontMatter.description}</blockquote>

## Resources

<!-- 
* [Nefer Mains Discord]()
* [Full Nefer Written Guide]()
* [Nefer Quick Guide]()
* [# Minute Video Guide to Nefer]()
-->

## Base Stats

import CharStatsTable from '@site/src/components/char/CharStatsTable'

<CharStatsTable char={char} />

## Attacks

import Skill from '@site/src/components/char/Skill'

<Tabs queryString="ability">
<TabItem value='na' label='Normal Attacks'>
<SkillIcon char={char} skill='na' />
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Normal Attack' />

<!--
frames and mv/s are left out: KQMsim does not have this character yet
everything else is from https://genshin-impact.fandom.com/wiki/Nefer and datamined ability data
-->

| String | Talent 9% | GU  | ICD      |
| :----- | :-------- | :-- | :------- |
| 1-Hit  | 64.72%    | 1U  | Standard |
| 2-Hit  | 63.86%    | 1U  | Standard |
| 3-Hit  | 42.91% ×2 | 1U  | Standard |
| 4-Hit  | 103.69%   | 1U  | Standard |

</div>
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Charged Attack' />

| String | Talent 9% | Stamina Cost                                      | GU  | ICD  |
| :----- | :-------- | :------------------------------------------------ | :-- | :--- |
| CA     | 222.50%   | 50 \(25 in Shadow Dance\), 18.15/s while charging | 1U  | None |

</div>
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Plunging Attack' />

| Damage Type     | Talent 9% |
| :-------------- | :-------- |
| Plunge DMG      | 104.41%   |
| Low Plunge DMG  | 208.77%   |
| High Plunge DMG | 260.76%   |

</div>

<!-- **Notes**

* MV/s are calculated using the shortest possible frames without any animation cancels, for different cancels see [below](#frames). -->

</TabItem>

<TabItem value='e' label='Skill'>
<SkillIcon char={char} skill='e' />
<div class='talent-columns'>
<Skill char={char} skill='e' />

| Attribute      | Skill DMG                |
| :------------- | :----------------------- |
| DMG \(T9%\)    | 129.85% ATK + 259.71% EM |
| Particles      | 2~3 \(1:2\)              |
| GU             | 1U                       |
| ICD            | Standard                 |
| Damage Element | Dendro                   |
| Damage Type    | Skill                    |
| Duration       | Shadow Dance: 9s         |
| CD             | 9s \(2 charges\)         |

| Phantasm Performance | Talent 9%               | GU  | ICD              | Damage Type |
| :------------------- | :---------------------- | :-- | :--------------- | :---------- |
| Nefer 1-Hit          | 41.89% ATK + 83.78% EM  | 1U  | Standard, shared | Charged     |
| Nefer 2-Hit          | 54.45% ATK + 108.91% EM | 1U  | Standard, shared | Charged     |
| Shades 1-Hit         | 163.20% EM              | 0U  | None             | Lunar-Bloom |
| Shades 2-Hit         | 163.20% EM              | 0U  | None             | Lunar-Bloom |
| Shades 3-Hit         | 217.60% EM              | 0U  | None             | Lunar-Bloom |

<!-- Snapshot is left out: KQMsim does not have it confirmed, needs in-game testing -->

</div>

<!-- **Notes**

*  -->

</TabItem>

<TabItem value='q' label='Burst'>
<SkillIcon char={char} skill='q' />
<div class='talent-columns'>
<Skill char={char} skill='q'/>

| Attribute                                     | 1-Hit                    | 2-Hit                     |
| :-------------------------------------------- | :----------------------- | :------------------------ |
| DMG \(T9%\)                                   | 381.89% ATK + 763.78% EM | 572.83% ATK + 1145.66% EM |
| DMG Bonus per Veil of Falsehood Stack \(T9%\) | 37%                      | 37%                       |
| GU                                            | 1U                       | 1U                        |
| ICD                                           | Standard, shared         | Standard, shared          |
| Damage Element                                | Dendro                   | Dendro                    |
| Damage Type                                   | Burst                    | Burst                     |
| Energy Cost                                   | 60                       | 60                        |
| Cooldown                                      | 15s                      | 15s                       |

<!-- Snapshot is left out: KQMsim does not have it confirmed, needs in-game testing -->

</div>

<!-- **Notes**

*  -->

</TabItem>
</Tabs>

## Frames

<!-- 
import charFrames from '@site/src/data/frames/Nefer.json'
import Frames from '@site/src/components/char/Frames'

<Frames data={charFrames} />
-->

## Ascension Passives

import Passive from '@site/src/components/char/Passive'

<Tabs queryString="passive">
<TabItem value='passive' label='Passive'>
<Passive char={char} passive={2} />
</TabItem>

<TabItem value='a1' label='Ascension 1'>
<Passive char={char} passive={0} />
</TabItem>

<TabItem value="a4" label="Ascension 4">
<Passive char={char} passive={1} />
</TabItem>
</Tabs>

## Constellations

import Constellation from '@site/src/components/char/Constellation'

<Tabs queryString="constellation">
<TabItem value='c1' label='C1'>
<Constellation char={char} constellation={1} />
</TabItem>

<TabItem value='c2' label='C2'>
<Constellation char={char} constellation={2} />
</TabItem>

<TabItem value='c3' label='C3'>
<Constellation char={char} constellation={3} />
</TabItem>

<TabItem value='c4' label='C4'>
<Constellation char={char} constellation={4} />
</TabItem>

<TabItem value='c5' label='C5'>
<Constellation char={char} constellation={5} />
</TabItem>

<TabItem value='c6' label='C6'>
<Constellation char={char} constellation={6} />
</TabItem>
</Tabs>

## Full Talent Values

import TalentsFull from '@site/src/components/char/TalentsFull'

<TalentsFull char={char}/>

## Evidence Vault

<Card item={require('../../evidence/characters/dendro/nefer.md')} />
