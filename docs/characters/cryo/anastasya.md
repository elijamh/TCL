---
description: The Tsaritsa, sovereign of all Snezhnaya and the Cryo Archon whom the Fatui serve — she who has sworn to defy the Heavenly Principles.
---

import char from '@site/src/data/characters/Anastasya.json'
import SkillIcon from '@site/src/components/char/SkillIcon'

# Anastasya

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

<Image img={require('/img/characters/gacha/Anastasya.png')} alt="Anastasya's gacha art" />
<blockquote>{frontMatter.description}</blockquote>

## Resources

<!-- 
* [Anastasya Mains Discord]()
* [Full Anastasya Written Guide]()
* [Anastasya Quick Guide]()
* [# Minute Video Guide to Anastasya]()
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
frames and mv/s are left out: KQMsim does not have a published frame source yet
everything else is from https://github.com/KQM-git/kqmsim
Fully-Charged Aimed Shot ICD is standard in the datamine, one per 2.5s on the wiki and none in KQMsim
Blessing of Honor ICD is 2.5s with every 2nd hit applying in the datamine and KQMsim, one per 2.5s on the wiki
-->

| Type  | Talent 9% | GU  | ICD |
| :---- | :-------- | :-- | :-- |
| 1-Hit | 72.79%    | -   | -   |
| 2-Hit | 74.03%    | -   | -   |
| 3-Hit | 46.38% ×2 | -   | -   |
| 4-Hit | 33.65% ×3 | -   | -   |
| 5-Hit | 120.73%   | -   | -   |

</div>
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Charged Attack' />

| Type                     | Talent 9% | GU  | ICD      |
| :----------------------- | :-------- | :-- | :------- |
| Aimed Shot               | 80.58%    | -   | -        |
| Fully-Charged Aimed Shot | 210.80%   | 1U  | Standard |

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

-->

</TabItem>

<TabItem value='e' label='Skill'>
<SkillIcon char={char} skill='e' />
<div class='talent-columns'>
<Skill char={char} skill='e' />

| Attribute      | Tap                 | Hold                   | Palestar Crown | Palestar Crown \(Stellar Glimmer\)                        |
| :------------- | :------------------ | :--------------------- | :------------- | :-------------------------------------------------------- |
| DMG \(T9%\)    | 200.94%             | 267.92%                | 108.80% ×2     | 57.12% \(Stellar-Conduct\) <br/> 85.68% \(Stellar Swirl\) |
| Particles      | 5 \(-\) \(15s ICD\) | 5 \(-\) \(15s ICD\)    | -              | -                                                         |
| GU             | 1U                  | 1U                     | 1U             | 0U                                                        |
| ICD            | None                | None                   | 1.6s           | None                                                      |
| Damage Element | Cryo                | Cryo                   | Cryo           | Cryo                                                      |
| Damage Type    | Skill               | Skill                  | Skill          | Stellar-Conduct or Stellar Swirl                          |
| Interval       | -                   | -                      | 2s             | 2s                                                        |
| Duration       | -                   | Blessing of Honor: 15s | 20s            | 20s                                                       |
| CD             | 15s                 | 15s                    | -              | -                                                         |

| Blessing of Honor | Talent 9% | Stellar-Conduct | Stellar Swirl |
| :---------------- | :-------- | :-------------- | :------------ |
| 1-Hit             | 106.59%   | 73.67%          | 110.51%       |
| 2-Hit             | 55.84% ×2 | 77.20%          | 115.79%       |
| 3-Hit             | 135.57%   | 93.71%          | 140.56%       |
| 4-Hit             | 50.01% ×3 | 107.10%         | 160.66%       |
| 5-Hit             | 60.24% ×3 | 130.68%         | 196.02%       |

| Attribute      | Blessing of Honor   | Blessing of Honor \(Stellar Glimmer\) |
| :------------- | :------------------ | :------------------------------------ |
| GU             | 1U                  | 0U                                    |
| ICD            | 2.5s/2 Hits, shared | None                                  |
| Damage Element | Cryo                | Cryo                                  |
| Damage Type    | Normal              | Stellar-Conduct or Stellar Swirl      |

<!-- Snapshot is left out: KQMsim does not have it confirmed, needs in-game testing -->

</div>

<!-- **Notes**

*  -->

</TabItem>

<TabItem value='q' label='Burst'>
<SkillIcon char={char} skill='q' />
<div class='talent-columns'>
<Skill char={char} skill='q'/>

| Attribute                                  | To the New World | Additional Palestar Crown Hit                             | The Evernight Yields to Dawn                                |
| :----------------------------------------- | :--------------- | :-------------------------------------------------------- | :---------------------------------------------------------- |
| DMG \(T9%\)                                | 340.68%          | 19.04% \(Stellar-Conduct\) <br/> 28.56% \(Stellar Swirl\) | 529.95% \(Stellar-Conduct\) <br/> 794.92% \(Stellar Swirl\) |
| Stellar Glimmer Reaction DMG Bonus \(T9%\) | 28.5%            | -                                                         | -                                                           |
| GU                                         | 1U               | 0U                                                        | 0U                                                          |
| ICD                                        | None             | None                                                      | None                                                        |
| Damage Element                             | Cryo             | Cryo                                                      | Cryo                                                        |
| Damage Type                                | Burst            | Stellar-Conduct or Stellar Swirl                          | Stellar-Conduct or Stellar Swirl                            |
| Energy Cost                                | 50               | -                                                         | 50                                                          |
| Duration                                   | 20s              | 20s                                                       | 14s                                                         |
| Cooldown                                   | 18s              | -                                                         | 18s                                                         |

| Attribute                   | Triumph                          | Doom 1-Hit \(Cryo\) | Doom 1-Hit                       | Doom 2-Hit                       | Doom 3-Hit                       |
| :-------------------------- | :------------------------------- | :------------------ | :------------------------------- | :------------------------------- | :------------------------------- |
| DMG \(T9%\)                 | -                                | 45.42% ×5           | -                                | -                                | -                                |
| Stellar-Conduct DMG \(T9%\) | 378.53%                          | -                   | 113.56%                          | 189.27%                          | 264.97%                          |
| Stellar Swirl DMG \(T9%\)   | 567.80%                          | -                   | 170.34%                          | 283.90%                          | 397.46%                          |
| GU                          | 0U                               | 1U                  | 0U                               | 0U                               | 0U                               |
| ICD                         | None                             | Standard            | None                             | None                             | None                             |
| Damage Element              | Cryo                             | Cryo                | Cryo                             | Cryo                             | Cryo                             |
| Damage Type                 | Stellar-Conduct or Stellar Swirl | Skill               | Stellar-Conduct or Stellar Swirl | Stellar-Conduct or Stellar Swirl | Stellar-Conduct or Stellar Swirl |

<!-- Snapshot is left out: KQMsim does not have it confirmed, needs in-game testing -->

</div>

<!-- **Notes**

*  -->

</TabItem>
</Tabs>

## Frames

<!-- 
import charFrames from '@site/src/data/frames/Anastasya.json'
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

<Card item={require('../../evidence/characters/cryo/anastasya.md')} />
