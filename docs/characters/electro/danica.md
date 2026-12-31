---
description: The Head Maid of Zapolyarny Palace, exacting in her duties and formidable in combat.
---

import char from '@site/src/data/characters/Danica.json'
import SkillIcon from '@site/src/components/char/SkillIcon'

# Danica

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

<Image img={require('/img/characters/gacha/Danica.png')} alt="Danica's gacha art" />
<blockquote>{frontMatter.description}</blockquote>

## Resources

<!-- 
* [Danica Mains Discord]()
* [Full Danica Written Guide]()
* [Danica Quick Guide]()
* [# Minute Video Guide to Danica]()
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
Storm Anchor Normal Attack ICD is standard in the datamine and KQMsim, 2.5s/1 hit on the wiki
-->

| String | Talent 9% |
| :----- | :-------- |
| 1-Hit  | 116.66%   |
| 2-Hit  | 106.72%   |
| 3-Hit  | 69.60% ×2 |
| 4-Hit  | 170.55%   |

</div>
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Charged Attack' />

| String       | Talent 9% | Stamina Cost |
| :----------- | :-------- | :----------- |
| Spinning DMG | 114.87%   | 40/s         |
| Final DMG    | 207.77%   | -            |

</div>
<div class='talent-columns'>
<Skill char={char} skill='na' sectionFilter='Plunging Attack' />

| Damage Type     | Talent 9% |
| :-------------- | :-------- |
| Plunge DMG      | 137.03%   |
| Low Plunge DMG  | 274.01%   |
| High Plunge DMG | 342.25%   |

</div>

<!-- **Notes**

-->

</TabItem>

<TabItem value='e' label='Skill'>
<SkillIcon char={char} skill='e' />
<div class='talent-columns'>
<Skill char={char} skill='e' />

| Attribute      | Skill DMG           | Will to Protect | Will to Purge   | Coordinated Attack |
| :------------- | :------------------ | :-------------- | :-------------- | :----------------- |
| DMG \(T9%\)    | 72.68%              | 115.33%         | 135.67%         | 64.74%             |
| Particles      | 5 \(-\) \(14s ICD\) | -               | -               | -                  |
| GU             | 1U                  | 0U              | 0U              | 1U                 |
| ICD            | None                | None            | None            | None               |
| Damage Element | Electro             | Electro         | Electro         | Electro            |
| Damage Type    | Skill               | Stellar-Conduct | Stellar-Conduct | Skill              |
| Interval       | -                   | -               | -               | 1.5s               |
| Duration       | Storm Anchor: 25s   | -               | -               | -                  |
| CD             | 18s                 | 16s             | -               | -                  |

| Storm Anchor | Talent 9% | GU  | ICD      |
| :----------- | :-------- | :-- | :------- |
| 1-Hit        | 125.24%   | 1U  | Standard |
| 2-Hit        | 114.57%   | 1U  | Standard |
| 3-Hit        | 74.71% ×2 | 1U  | Standard |
| 4-Hit        | 183.09%   | 1U  | Standard |

| Attribute                 | Royal Aegis        |
| :------------------------ | :----------------- |
| Shield Absorption \(T9%\) | 396.90% ATK + 2976 |

<!-- Snapshot is left out: KQMsim does not have it confirmed, needs in-game testing -->

</div>

<!-- **Notes**

*  -->

</TabItem>

<TabItem value='q' label='Burst'>
<SkillIcon char={char} skill='q' />
<div class='talent-columns'>
<Skill char={char} skill='q'/>

| Attribute                   | 1-Hit                      | 2/3/4-Hit                           | 5-Hit                      |
| :-------------------------- | :------------------------- | :---------------------------------- | :------------------------- |
| DMG \(T9%\)                 | 127.13%                    | 20.07%                              | 147.21%                    |
| Stellar-Conduct DMG \(T9%\) | 75.17%                     | -                                   | 112.70%                    |
| GU                          | 1U \(Stellar-Conduct: 0U\) | 2-Hit and 4-Hit: 0U <br/> 3-Hit: 1U | 1U \(Stellar-Conduct: 0U\) |
| ICD                         | None                       | None                                | None                       |
| Damage Element              | Electro                    | Electro                             | Electro                    |
| Damage Type                 | Burst \(Stellar-Conduct\)  | Burst                               | Burst \(Stellar-Conduct\)  |
| Energy Cost                 | 60                         | 60                                  | 60                         |
| Cooldown                    | 18s                        | 18s                                 | 18s                        |

| Attribute                          | Maid: Royal Guard               | Maid: Cleaner |
| :--------------------------------- | :------------------------------ | :------------ |
| ATK Bonus \(T9%\)                  | 9.5% of Danica's ATK, up to 380 | -             |
| Will to Purge DMG Increase \(T9%\) | -                               | 66.37%        |
| Duration                           | 20s                             | 20s           |

<!-- Snapshot is left out: KQMsim does not have it confirmed, needs in-game testing -->

</div>

<!-- **Notes**

*  -->

</TabItem>
</Tabs>

## Frames

<!-- 
import charFrames from '@site/src/data/frames/Danica.json'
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

<Card item={require('../../evidence/characters/electro/danica.md')} />
