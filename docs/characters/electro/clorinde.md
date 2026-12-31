---
description: An undefeated Champion Duelist. Sword in hand, she defends justice in the Court of Fontaine.
---

import char from '@site/src/data/characters/Clorinde.json'
import SkillIcon from '@site/src/components/char/SkillIcon'

# Clorinde

<!-- Remove this warning when adding the basic mechs ticket -->
:::caution
This character has not yet had their findings added to the TCL. Most information will be unavailable.
:::


import Image from '@theme/IdealImage'

<Image img={require('/img/characters/gacha/Clorinde.png')} alt="Clorinde's gacha art" />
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
frames are from https://docs.google.com/spreadsheets/d/1phqJvYI0JrhBQ5NHPftz4RkhNQ1M798a-zfZb25wl9A/edit and https://github.com/KQM-git/kqmsim, mv/s is Talent 9% * 60 / frames
-->

| String | Talent 9% | Frames | MV/s      |
| :----- | :-------- | :----- | :-------- |
| 1-Hit  | 99.32%    | 19     | 313.64%/s |
| 2-Hit  | 94.85%    | 12     | 474.25%/s |
| 3-Hit  | 62.80% ×2 | 40     | 188.40%/s |
| 4-Hit  | 42.50% ×3 | 32     | 239.06%/s |
| 5-Hit  | 165.37%   | 60     | 165.37%/s |

</div>
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Charged Attack' />

| String | Talent 9% | Frames | MV/s      | Stamina Cost |
| :----- | :-------- | :----- | :-------- | :----------- |
| CA     | 235.42%   | 66     | 214.02%/s | 20           |

</div>
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Plunging Attack' />

| Damage Type     | Talent 9% |
| :-------------- | :-------- |
| Plunge DMG      | 117.46%   |
| Low Plunge DMG  | 234.86%   |
| High Plunge DMG | 293.36%   |

</div>

**Notes**

* MV/s are calculated using the shortest possible frames without any animation cancels, for different cancels see [below](#frames).

</TabItem>

<TabItem value='e' label='Skill'>
<SkillIcon char={char} skill='e' />
<div class='talent-columns'>
<Skill char={char} skill='e' />

| Attribute      | Swift Hunt \(Below 100% BoL\)      | Swift Hunt \(≥100% BoL\) | Impale the Night \(0% BoL\) | Impale the Night \(Below 100% BoL\) | Impale the Night: Pact \(≥100% BoL\) | Surging Blade |
| :------------- | :--------------------------------- | :----------------------- | :-------------------------- | :---------------------------------- | :----------------------------------- | :------------ |
| DMG \(T9%\)    | 71.26%                             | 49.17%                   | 60.58%                      | 80.77%                              | 46.14% ×3                            | 73.44%        |
| Healing        | -                                  | -                        | -                           | 104% BoL                            | 110% BoL                             | -             |
| BoL Gained     | 35% Max HP                         | -                        | -                           | -                                   | -                                    | -             |
| Particles      | 1 \(-\) per hit \(2s ICD, shared\) | Shared                   | Shared                      | Shared                              | Shared                               | -             |
| GU             | 1U                                 | 1U                       | 1U                          | 1U                                  | 1U                                   | 0U            |
| ICD            | Standard, shared                   | Standard, shared         | Standard, shared            | Standard, shared                    | Standard, shared                     | None          |
| Damage Element | Electro                            | Electro                  | Electro                     | Electro                             | Electro                              | Electro       |
| Damage Type    | Normal                             | Normal                   | Normal                      | Normal                              | Normal                               | Skill         |
| Interval       | -                                  | -                        | -                           | -                                   | -                                    | 10s           |

| Attribute | Night Vigil |
| :-------- | :---------- |
| Duration  | 7.5s        |
| CD        | 16s         |

<!-- Snapshot is left out: KQMsim does not have it confirmed, needs in-game testing -->

</div>

**Notes**


</TabItem>

<TabItem value='q' label='Burst'>
<SkillIcon char={char} skill='q' />
<div class='talent-columns'>
<Skill char={char} skill='q'/>

| Attribute      | Burst       |
| :------------- | :---------- |
| DMG \(T9%\)    | 215.70% ×5  |
| BoL Gained     | 114% Max HP |
| GU             | 1U          |
| ICD            | Standard    |
| Damage Element | Electro     |
| Damage Type    | Burst       |
| Energy Cost    | 60          |
| Cooldown       | 15s         |

<!-- Snapshot is left out: KQMsim does not have it confirmed, needs in-game testing -->

</div>

**Notes**


</TabItem>
</Tabs>

## Frames

import charFrames from '@site/src/data/frames/Clorinde.json'
import Frames from '@site/src/components/char/Frames'

<Frames data={charFrames} source="https://docs.google.com/spreadsheets/d/1phqJvYI0JrhBQ5NHPftz4RkhNQ1M798a-zfZb25wl9A/edit" />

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

<Card item={require('../../evidence/characters/electro/clorinde.md')} />
