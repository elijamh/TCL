---
description: A Huitztlan Saurian Hunter skilled at counting costs.
---

import char from '@site/src/data/characters/Kinich.json'
import SkillIcon from '@site/src/components/char/SkillIcon'

# Kinich

:::caution
This character has not yet had their findings added to the TCL. Most information will be unavailable.
:::

import Image from '@theme/IdealImage'

<Image img={require('/img/characters/gacha/Kinich.png')} alt="Kinich's gacha art" />
<blockquote>{frontMatter.description}</blockquote>

## Resources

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
frames are from https://docs.google.com/spreadsheets/d/1LAzshEMfE5tN-9iAA1sl4aQI9L-A9HGeLSPTk4e21L0/edit and https://github.com/KQM-git/kqmsim, mv/s is Talent 9% * 60 / frames
-->

| String  | Talent 9% | Frames | MV/s      |
| :------ | :-------- | :----- | :-------- |
| 1-Hit   | 181.86%   | 30     | 363.72%/s |
| 2-Hit   | 152.31%   | 41     | 222.89%/s |
| 3-Hit   | 226.89%   | 75     | 181.51%/s |
| Mid-Air | 308.10%   | -      | -         |

</div>
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Charged Attack' />

<!-- CA frames are left out: the sheet and KQMsim only have CA -> Walk. Mid-Air frames have not been counted either -->

| String | Talent 9% | Stamina Cost |
| :----- | :-------- | :----------- |
| CA     | 88.95% ×3 | 50           |

</div>
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Plunging Attack' />

| Damage Type     | Talent 9% |
| :-------------- | :-------- |
| Plunge DMG      | 137.03%   |
| Low Plunge DMG  | 274.01%   |
| High Plunge DMG | 342.25%   |

</div>

**Notes**

* MV/s are calculated using the shortest possible frames without any animation cancels, for different cancels see [below](#frames).

</TabItem>

<TabItem value='e' label='Skill'>
<SkillIcon char={char} skill='e' />
<div class='talent-columns'>
<Skill char={char} skill='e' />

| Attribute      | Loop Shot                   | Scalespiker Cannon                     |
| :------------- | :-------------------------- | :------------------------------------- |
| DMG \(T9%\)    | 97.38% ×2                   | 1168.65%                               |
| Particles      | -                           | 5 \(-\), once per Nightsoul's Blessing |
| GU             | 1U                          | 1U                                     |
| ICD            | 2s                          | 1.2s                                   |
| Damage Element | Dendro                      | Dendro                                 |
| Damage Type    | Skill \(Nightsoul-aligned\) | Skill \(Nightsoul-aligned\)            |

| Attribute                   | Nightsoul's Blessing                     |
| :-------------------------- | :--------------------------------------- |
| Nightsoul Points            | 20                                       |
| Nightsoul Point Generation  | 2/s, +3 per Loop Shot, +4 per Blind Spot |
| Nightsoul Point Consumption | All points per Scalespiker Cannon        |
| Duration                    | 10s                                      |
| CD                          | 18s                                      |

<!-- Snapshot is left out: KQMsim does not have it confirmed, needs in-game testing -->

</div>

<!-- **Notes**

*  -->

</TabItem>

<TabItem value='q' label='Burst'>
<SkillIcon char={char} skill='q' />
<div class='talent-columns'>
<Skill char={char} skill='q'/>

| Attribute      | Skill DMG                   | Dragon Breath                   |
| :------------- | :-------------------------- | :------------------------------ |
| DMG \(T9%\)    | 227.80%                     | 205.25%                         |
| GU             | 1U                          | 1U                              |
| ICD            | Standard                    | Standard, shared with Skill DMG |
| Damage Element | Dendro                      | Dendro                          |
| Damage Type    | Burst \(Nightsoul-aligned\) | Burst \(Nightsoul-aligned\)     |
| Interval       | -                           | ~2.5s                           |
| Energy Cost    | 70                          | -                               |
| Duration       | 15s                         | 15s                             |
| Cooldown       | 18s                         | -                               |

<!-- Snapshot is left out: KQMsim does not have it confirmed, needs in-game testing -->

</div>

<!-- **Notes**

*  -->

</TabItem>
</Tabs>

## Frames

import charFrames from '@site/src/data/frames/Kinich.json'
import Frames from '@site/src/components/char/Frames'

<Frames data={charFrames} source="https://docs.google.com/spreadsheets/d/1LAzshEMfE5tN-9iAA1sl4aQI9L-A9HGeLSPTk4e21L0/edit" />

## Ascension Passives

import Passive from '@site/src/components/char/Passive'

<Tabs queryString="passive">
<TabItem value='passive' label="Passive">
<Passive char={char} passive={3} />
</TabItem>

<TabItem value='nightsoul' label="Night Realm's Gift">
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

<Card item={require('../../evidence/characters/dendro/kinich.md')} />
