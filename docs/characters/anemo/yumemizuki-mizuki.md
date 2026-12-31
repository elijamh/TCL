---
description: A shareholder of Aisa Bathhouse, a baku, and a clinical psychologist. Dedicated to the dispersal of nightmares, and to bringing people peace of mind.
---

import char from '@site/src/data/characters/Yumemizuki_Mizuki.json'
import SkillIcon from '@site/src/components/char/SkillIcon'

# Yumemizuki Mizuki

<!-- Remove this warning when adding the basic mechs ticket -->
:::caution
This character has not yet had their findings added to the TCL. Most information will be unavailable.
:::

import Image from '@theme/IdealImage'

<Image img={require('/img/characters/gacha/Yumemizuki_Mizuki.png')} alt="Yumemizuki Mizuki's gacha art" />
<blockquote>{frontMatter.description}</blockquote>

## Resources

<!-- 
* [Yumemizuki Mizuki Mains Discord]()
* [Full Yumemizuki Mizuki Written Guide]()
* [Yumemizuki Mizuki Quick Guide]()
* [# Minute Video Guide to Yumemizuki Mizuki]()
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
frames are from https://docs.google.com/spreadsheets/d/1ZeZ9wSU_sicb6rmPEPPEq47SEFRi-e-lsF8Te4Ri_BQ/edit and https://github.com/KQM-git/kqmsim, mv/s is Talent 9% * 60 / frames
-->

| String | Talent 9% | Frames | MV/s      | GU  | ICD      |
| :----- | :-------- | :----- | :-------- | :-- | :------- |
| 1-Hit  | 88.87%    | 18     | 296.23%/s | 1U  | Standard |
| 2-Hit  | 79.75%    | 37     | 129.32%/s | 1U  | Standard |
| 3-Hit  | 121.33%   | 73     | 99.72%/s  | 1U  | Standard |

</div>
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Charged Attack' />

| String | Talent 9% | Frames | MV/s      | Stamina Cost | GU  | ICD  |
| :----- | :-------- | :----- | :-------- | :----------- | :-- | :--- |
| CA     | 221.00%   | 62     | 213.87%/s | 50           | 1U  | None |

</div>
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Plunging Attack' />

| Damage Type     | Talent 9% |
| :-------------- | :-------- |
| Plunge DMG      | 104.41%   |
| Low Plunge DMG  | 208.77%   |
| High Plunge DMG | 260.76%   |

</div>

**Notes**

* MV/s are calculated using the shortest possible frames without any animation cancels, for different cancels see [below](#frames).

</TabItem>

<TabItem value='e' label='Skill'>
<SkillIcon char={char} skill='e' />
<div class='talent-columns'>
<Skill char={char} skill='e' />

| Attribute                       | Skill DMG                                       | Continuous Attack                               |
| :------------------------------ | :---------------------------------------------- | :---------------------------------------------- |
| DMG \(T9%\)                     | 98.16%                                          | 76.35%                                          |
| Swirl DMG Bonus \(T9%\)         | 42% per 100 EM                                  | 42% per 100 EM                                  |
| Stellar Swirl DMG Bonus \(T9%\) | 4.2% per 100 EM                                 | 4.2% per 100 EM                                 |
| Particles                       | 1 \(-\) per hit \(0.5s ICD\), up to 4 per Skill | 1 \(-\) per hit \(0.5s ICD\), up to 4 per Skill |
| GU                              | 1U                                              | 1U                                              |
| ICD                             | None                                            | 1.2s                                            |
| Damage Element                  | Anemo                                           | Anemo                                           |
| Damage Type                     | Skill                                           | Skill                                           |
| Interval                        | -                                               | 0.73s                                           |
| Duration                        | -                                               | 5s                                              |
| CD                              | 15s                                             | -                                               |

<!-- Snapshot is left out: KQMsim does not have it confirmed, needs in-game testing -->

</div>

<!-- **Notes**

*  -->

</TabItem>

<TabItem value='q' label='Burst'>
<SkillIcon char={char} skill='q' />
<div class='talent-columns'>
<Skill char={char} skill='q'/>

| Attribute       | Burst   | Munen Shockwave                      |
| :-------------- | :------ | :----------------------------------- |
| DMG \(T9%\)     | 159.94% | 119.95%                              |
| Healing \(T9%\) | -       | 221.95% EM + 640, doubled for Mizuki |
| GU              | 2U      | 1U                                   |
| ICD             | None    | Standard                             |
| Damage Element  | Anemo   | Anemo                                |
| Damage Type     | Burst   | Burst                                |
| Energy Cost     | 60      | -                                    |
| Interval        | -       | 1.5s                                 |
| Duration        | -       | 12s                                  |
| Cooldown        | 15s     | -                                    |

<!-- Snapshot is left out: KQMsim does not have it confirmed, needs in-game testing -->

</div>

<!-- **Notes**

*  -->

</TabItem>
</Tabs>

## Frames

import charFrames from '@site/src/data/frames/Yumemizuki_Mizuki.json'
import Frames from '@site/src/components/char/Frames'

<Frames data={charFrames} source="https://docs.google.com/spreadsheets/d/1ZeZ9wSU_sicb6rmPEPPEq47SEFRi-e-lsF8Te4Ri_BQ/edit" />

## Ascension Passives

import Passive from '@site/src/components/char/Passive'

<Tabs queryString="passive">
<TabItem value="witchsrevelation" label="Witch's Revelation" >
<Passive char={char} passive={3} />
</TabItem>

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
<Constellation char={char} constellation={1} buffedTitle="Witch's Revelation" />
</TabItem>

<TabItem value='c2' label='C2'>
<Constellation char={char} constellation={2} buffedTitle="Witch's Revelation" />
</TabItem>

<TabItem value='c3' label='C3'>
<Constellation char={char} constellation={3} />
</TabItem>

<TabItem value='c4' label='C4'>
<Constellation char={char} constellation={4} buffedTitle="Witch's Revelation" />
</TabItem>

<TabItem value='c5' label='C5'>
<Constellation char={char} constellation={5} />
</TabItem>

<TabItem value='c6' label='C6'>
<Constellation char={char} constellation={6} buffedTitle="Witch's Revelation" />
</TabItem>
</Tabs>

## Full Talent Values

import TalentsFull from '@site/src/components/char/TalentsFull'

<TalentsFull char={char}/>

## Evidence Vault

<Card item={require('../../evidence/characters/anemo/yumemizuki-mizuki.md')} />
