---
description: A young prodigy detective from the Tenryou Commission. His senses are sharp and his thoughts are clear.
---

import char from '@site/src/data/characters/Shikanoin_Heizou.json'
import SkillIcon from '@site/src/components/char/SkillIcon'

# Shikanoin Heizou

import Image from '@theme/IdealImage'

<Image img={require('/img/characters/gacha/Shikanoin_Heizou.png')} alt="Shikanoin Heizou's gacha art" />
<blockquote>{frontMatter.description}</blockquote>

## Resources

* [Full Heizou Written Guide](https://keqingmains.com/heizou/)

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

| String | Talent 9%                | Frames | MV/s      |
| :----- | :----------------------- | :----- | :-------- |
| 1-Hit  | 63.71%                   | 26     | 147.02%/s |
| 2-Hit  | 62.65%                   | 23     | 163.43%/s |
| 3-Hit  | 86.8%                    | 53     | 98.26%/s  |
| 4-Hit  | 25.13% + 27.64% + 32.67% | 45     | 113.92%/s |
| 5-Hit  | 104.46%                  | 78     | 80.35%/s  |

</div>
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Charged Attack' />

| String | Talent 9% | Frames | MV/s      |
| :----- | :-------- | :----- | :-------- |
| CA     | 124.1%    | 48     | 155.13%/s |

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
* It is possible to dragon strike with N1C.
* When swapping out of CA, it's slightly faster to N1 cancel into a swap than doing it normally.

</TabItem>

<TabItem value='e' label='Skill'>
<SkillIcon char={char} skill='e' />
<div class='talent-columns'>
<Skill char={char} skill='e' />

| Attribute                    | Skill                                                                    |
| :--------------------------- | :----------------------------------------------------------------------- |
| Skill DMG \(T9%\)            | 386.78%                                                                  |
| Declension DMG Bonus \(T9%\) | 96.7%/stack                                                              |
| Conviction DMG Bonus         | 193.39%                                                                  |
| Particles                    | 0-1 Stack: 2 \(-\) <br/> 2-3 Stacks: 2~3 \(1:1\) <br/> 4 Stacks: 3 \(-\) |
| GU                           | 2U                                                                       |
| ICD                          | None                                                                     |
| Snapshot                     | -                                                                        |
| Damage Element               | Anemo                                                                    |
| Damage Type                  | Elemental Skill                                                          |
| Declension Duration          | 60s                                                                      |
| CD                           | 10s                                                                      |

</div>

**Notes**

* **Declension** stacks persist when Heizou is swapped off or interrupted.
* Heizou can get and keep **Declension** stacks by holding E and teleporting as soon as he reaches 4 stacks.

</TabItem>

<TabItem value='q' label='Burst'>
<SkillIcon char={char} skill='q' />
<div class='talent-columns'>
<Skill char={char} skill='q'/>

| Attribute      | Fudou Style Vacuum Slugger | Windmuster Iris  |
| :------------- | :------------------------- | :--------------- |
| DMG \(T9%\)    | 534.97%                    | 36.48%           |
| GU             | 1U                         | 1U               |
| ICD            | None                       | None             |
| Snapshot       | Snapshot                   | Snapshot         |
| Damage Element | Anemo                      | Absorbed Element |
| Damage Type    | Elemental Burst            | Elemental Burst  |
| Energy Cost    | 40                         | 40               |
| CD             | 12s                        | 12s              |

</div>

**Notes**

* **Windmuster Kick** can't damage ores or enemy Geo Constructs, unlike Heizou's Normal Attack, Charged Attack, and Elemental Skill.
* **Windmuster Kick** does not have a damage cap.

</TabItem>
</Tabs>

## Frames

import charFrames from '@site/src/data/frames/Shikanoin_Heizou.json'
import Frames from '@site/src/components/char/Frames'

<Frames data={charFrames} />

## Ascension Passives

import Passive from '@site/src/components/char/Passive'

<Tabs queryString="passive">
<TabItem value='passive' label='Passive'>
<Passive char={char} passive={2} />
</TabItem>

<TabItem value='a1' label='Ascension 1'>
<Passive char={char} passive={0} />

**Notes**

* Swirling objects doesn't give Heizou any **Declension** stacks.

</TabItem>

<TabItem value="a4" label="Ascension 4">
<Passive char={char} passive={1} />
</TabItem>
</Tabs>

## Constellations

import ConstellationsFull from '@site/src/components/char/ConstellationsFull'

<ConstellationsFull char={char} />

## Full Talent Values

import TalentsFull from '@site/src/components/char/TalentsFull'

<TalentsFull char={char} />

## Evidence Vault

<Card item={require('../../evidence/characters/anemo/shikanoin-heizou.md')} />
