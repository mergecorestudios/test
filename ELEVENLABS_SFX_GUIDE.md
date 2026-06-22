# Slime Evolve — Guía de efectos de sonido para ElevenLabs (v2, prompts corregidos)

**Proyecto:** Slime Merge Evolve (Merge Conquest)  
**Fecha:** 22 jun 2026  
**Alcance:** Todo el gameplay audiovisual **excepto UI** (ya cubierto con asset comprado)  
**Estado del código:** No hay audio de gameplay implementado — solo `SfxVolume` en ajustes/guardado. Todo lo listado aquí es **nuevo trabajo**.

> **Esta versión (v2)** reescribe todos los prompts aplicando las mejores prácticas oficiales de ElevenLabs Sound Effects (ver §2.6). Resumen de cambios: prefijo global más corto y concreto, eliminación de referencias de marca y de colores que el modelo de audio no interpreta, conversión de negaciones ("no gore", "not scary") a descripciones positivas, y uso explícito de terminología de audio (*impact, whoosh, loop, one-shot, braam, drone*). El objetivo es que cada clip suene **más cerca de la intención original**.

---

## 1. Resumen ejecutivo

| Métrica | Valor |
|---------|-------|
| Criaturas bespoke | 12 |
| Skills en juego | 39 (38 en `skills.csv` + `surplus_energy`) |
| Biomas jugables | 3 (Forest → Desert → Snow) |
| Clips estimados (mínimo viable) | ~120 one-shots + ~8 loops |
| Clips estimados (producción completa) | ~200–250 |

**Género:** RPG de acción top-down en portrait, estilo Archero (auto-melee + skills activas), loop kill → loot → fusion → romper muros DPS.

**Estilo visual (fuente de verdad):** **Cozy-Candy Chibi-Threat** — low-poly dulce, chibi amenazante, sin gore, feedback jugoso. *(Nota: este nombre de estilo es para el equipo, no para el prompt; ver §2.6.)*

---

## 2. Cómo usar ElevenLabs para este juego

### 2.1 Modelo y parámetros recomendados

| Parámetro | Valor recomendado | Cuándo |
|-----------|-------------------|--------|
| **model_id** | `eleven_text_to_sound_v2` (opcional; si se omite usa el último modelo SFX) | Siempre |
| **prompt_influence** | `0.65–0.80` | One-shots de combate (impactos, casts) — sigue el texto de forma literal |
| **prompt_influence** | `0.30–0.50` | Ambientes y loops orgánicos — deja variación creativa y textura |
| **duration_seconds** | Explícito (ver tabla por clip). Rango válido `0.1–30 s`. Si se omite, ElevenLabs lo deduce del prompt | One-shots ≤ 3 s |
| **loop** | `true` | Ambientes de bioma y zonas persistentes (tornado, vórtice). Para loops largos, generar ~10–30 s con `loop=true` |
| **output_format** | `mp3_44100_128` para entrega rápida; el **WAV de ElevenLabs sale a 48 kHz** (remuestrear a 44.1 kHz al importar a Unity si se desea) | Importar a Unity como `.wav`/`.ogg` |

> **Nota sobre `prompt_influence`:** el default de ElevenLabs es `0.3`. Subirlo hace que el modelo siga el texto **literalmente**; por eso ahora que los prompts son concretos y sin adjetivos abstractos, valores medios-altos (`0.65–0.80`) dan combate definido sin "robotizar" el sonido. En ambientes conviene bajarlo para que el modelo añada textura natural.

### 2.2 Fórmula de prompt (3 elementos obligatorios)

Cada prompt debe incluir:

1. **Fuente** — qué produce el sonido (slime, criatura, elemento), descrito con **onomatopeya/material** que el modelo sí renderiza (*squelch, pop, crackle, gelatin, chime*).
2. **Perspectiva acústica** — sonido **seco y cercano**, sin reverb cinematográfica, mezclado para altavoz de móvil. *(El concepto "top-down" es visual y no se traduce a audio; lo que importa es la distancia/espacio.)*
3. **Carácter acústico** — cartoon, jugoso, brillante y dulce, transitorio limpio y corto.

> **Orden recomendado:** pon primero el evento sonoro concreto (lo más importante) y deja el color de estilo al final. El modelo da más peso a lo que aparece antes.

### 2.3 Prefijo de estilo global (copiar en todos los prompts → `[PREFIJO]`)

```
Stylized cartoon mobile game sound effect, bright and playful, clean punchy transient, light bouncy sweet character, dry and close, mixed for a small phone speaker, 
```

*Por qué cambió:* el prefijo anterior incluía la marca "like Clash Royale" (el modelo de audio no mapea marcas a sonido), el término abstracto "chibi-threat style" (no renderizable) y la negación "no gore no realism" (las negaciones pueden introducir justo el concepto que se quiere evitar). Este prefijo es más corto, 100 % descriptivo y mezcla-listo.

### 2.4 Sufijos por elemento (añadir según skill/criatura → `+ Elemento`)

| Elemento | Sufijo de color sonoro |
|----------|------------------------|
| **Fire** | warm crackle, soft airy whoosh, candy-pop fizz, smooth rounded low end |
| **Water** | bubbly splash, gentle liquid shimmer, droplet sparkle |
| **Earth** | deep rounded thud, gravel rumble, stone crumble, soft muffled low end |
| **Wind** | airy swoosh, fluttering leaves, light whistle |
| **Lightning** | bright electric zap, snappy crackle, fizzy spark pop |
| **Shadow** | muffled airy hiss, soft whooshing wisp, gentle dreamy shimmer |
| **Light** | golden bell chime, radiant ping, shimmering sparkle |
| **Neutral** | soft gelatin squelch, springy jelly bounce |

*Por qué cambió:* se quitaron los colores literales ("purple-yellow", "purple wisp") porque el color no es una dimensión sonora, y la negación "no harsh distortion" / "not horror" se reemplazó por descriptores positivos ("smooth rounded low end", "gentle dreamy shimmer").

### 2.5 Cómo describir el carácter (en positivo)

ElevenLabs Sound Effects **no tiene prompt negativo**: escribir "no scream", "no gore", "not scary" puede hacer que el modelo evoque ese concepto. Describe siempre lo que **sí** quieres:

| En vez de… | Escribe… |
|------------|----------|
| "no gore, no realism" | "stylized cartoon, soft and bouncy" |
| "not scary / not horror" | "cute, gentle, friendly tone" |
| "no harsh distortion" | "smooth rounded tone, clean transient" |
| referencias de marca ("like Clash Royale") | descriptores acústicos concretos ("bright punchy arcade feedback") |
| colores ("mint green", "purple-blue") | materiales/textura ("gelatin squelch", "airy wisp") |

Además:
- Evita explosiones cinematográficas demasiado graves (móvil, altavoz pequeño): pide "soft cartoon boom, smooth low end" en lugar de "deep cinematic explosion".
- Mantén los ambientes poco densos para que no compitan con el SFX de combate: "gentle", "distant", "subtle".

### 2.6 Principios de prompting aplicados en esta versión (v2)

Basado en la guía oficial de ElevenLabs Sound Effects:

1. **Específico y conciso** — describir el evento real ("heavy wooden door creaking") supera a adjetivos abstractos de marca o estilo.
2. **Terminología de audio** — usar *impact, whoosh, ambience, one-shot, loop, braam, glitch, drone* guía el motor con precisión.
3. **Secuencias para sonidos compuestos** — usar "then / followed by / ending in" para charges→release (p. ej. "wind-up rising crackle, ending in a soft boom").
4. **Sin negaciones** — el carácter se define en positivo (§2.5).
5. **El orden importa** — primero el evento sonoro, luego el color de estilo.
6. **Duración explícita** — fija `duration_seconds` por clip para clips ≤ 3 s; deja que el modelo deduzca solo cuando no importe.

---

## 3. Inventario completo de SFX (sin UI)

### Leyenda de prioridad

| Prioridad | Significado |
|-----------|-------------|
| **P0** | Sin esto el juego se siente roto |
| **P1** | Core loop completo |
| **P2** | Polish / identidad por criatura-skill |
| **P3** | Nice-to-have / passives sutiles |

---

## 4. Jugador / Slime

| ID | Trigger (código) | Duración | Prioridad | Prompt ElevenLabs |
|----|------------------|----------|-----------|-------------------|
| `slime_footstep_loop` | `SlimePlayerAnimator` — Walk | 2 s loop | P1 | `[PREFIJO] seamless loop of soft gelatin footsteps squelching on grass, bouncy wet slime steps in a gentle steady rhythm` |
| `slime_melee_swing` | `SlimeMeleeAttack.MeleeAttackFired` | 0.3 s | P0 | `[PREFIJO] quick slime whip swing through the air, soft gelatin whoosh, light and springy` |
| `slime_melee_hit` | impacto melee genérico | 0.4 s | P0 | `[PREFIJO] cartoon slime punch impact on a creature, soft squishy pop with a tiny sparkle, satisfying contact` |
| `slime_ranged_shoot` | `SlimeRangedAttack.AttackFired` | 0.35 s | P0 | `[PREFIJO] slime blob projectile launch, wet pop followed by an airy whoosh` |
| `slime_projectile_travel` | `SlimeRangedProjectileView` | 0.5 s | P1 | `[PREFIJO] small gelatin orb flying through the air, light bubbly whoosh, short loopable fragment` |
| `slime_projectile_hit` | impacto proyectil slime | 0.35 s | P0 | `[PREFIJO] slime blob splat impact on an enemy, wet cartoon splat with a tiny splash` |
| `slime_hurt` | `SlimeHealth` — daño recibido | 0.5 s | P0 | `[PREFIJO] cute slime hurt squeak, soft gentle yelp blip, springy jelly wobble` |
| `slime_dodge` | `PassiveDodgeChanceLogic.TryDodge` / Wind Reflexes | 0.4 s | P1 | `[PREFIJO] quick evasive air dash whoosh, light airy slip aside` |
| `slime_death` | `SlimeDeathPresentation` → `SlimeDeathBurst` | 1.2 s | P0 | `[PREFIJO] slime hero deflating and popping into sparkles, soft gentle defeat, light and friendly` |
| `slime_knockback` | `SlimePlayerDamageable` — knockback | 0.4 s | P2 | `[PREFIJO] soft body skidding across the ground, springy cartoon tumble` |
| `slime_stun` | stun aplicado al jugador | 0.6 s | P2 | `[PREFIJO] dizzy cartoon stars twinkling ping, brief wobbling disoriented tone` |
| `slime_heal_tick` | HoT / `IHealable.Heal` en jugador | 0.3 s | P1 | `[PREFIJO] tiny restorative sparkle chime, warm friendly heal ping` |
| `slime_crit_hit` | `PlayerCritUtility.ApplyCrit` | 0.35 s | P1 | `[PREFIJO] extra sharp critical hit accent, bright sparkle pop layered over the impact, satisfying jackpot feel` |
| `slime_level_up` | `LevelUpEvent` | 1.0 s | P2 | `[PREFIJO] short triumphant level-up fanfare sting, bright ascending chime, cozy mobile RPG` |
| `slime_xp_gain` | `XPGainedEvent` (sutil) | 0.25 s | P3 | `[PREFIJO] tiny XP tick blip, soft positive ping` |

---

## 5. Combate genérico (criaturas)

| ID | Trigger | Duración | Prioridad | Prompt ElevenLabs |
|----|---------|----------|-----------|-------------------|
| `creature_spawn` | `CreatureSpawner` — aparición | 0.5 s | P1 | `[PREFIJO] magical creature pop-in spawn, soft poof with an elemental shimmer, like a collectible toy appearing` |
| `creature_hit_generic` | `CreatureHitFeedback` / `CreatureDamageFlashView` | 0.3 s | P0 | `[PREFIJO] generic cartoon creature hit, soft thud with a tiny yelp blip, light and gentle` |
| `creature_hit_super_effective` | `CreatureCombat` — multiplicador elemental fuerte | 0.4 s | P1 | `[PREFIJO] super-effective elemental hit accent, bright extra sparkle crunch, satisfying weakness pop` |
| `creature_death_generic` | `CreatureKilledEvent` (capa base bajo burst específico) | 0.6 s | P0 | `[PREFIJO] cute enemy dissolving pop, collectible card poofing away with a soft sparkle` |
| `creature_knockback` | `IKnockbackable.ApplyKnockback` | 0.35 s | P2 | `[PREFIJO] cartoon body shove and skid, light thumping slide` |
| `creature_pull` | `IPullable` — succión | 0.5 s | P2 | `[PREFIJO] magical suction pull whoosh toward the center, cartoon vacuum tug` |
| `creature_stun_apply` | `StunStatusBehaviour` | 0.5 s | P1 | `[PREFIJO] stun impact bonk, brief dizzy bell ring with cartoon stars` |
| `creature_stun_loop` | stun activo (opcional loop corto) | 1.5 s loop | P3 | `[PREFIJO] subtle dizzy wobble tone, muted cartoon confusion, seamless loop` |
| `creature_patrol_shuffle` | `CreatureDormantPatrol` | 0.4 s | P3 | `[PREFIJO] tiny idle creature shuffle step, soft pebble scrape` |
| `creature_aggro_alert` | criatura detecta al jugador | 0.35 s | P2 | `[PREFIJO] short alert chirp as the enemy notices the player, playful menace` |

---

## 6. Criaturas — ataques, skills y muertes (12)

### 6.1 Embertail (Fire — ranged skirmisher)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `embertail_flame_shoot` | `EmbertailFlameProjectile` / `BasicAttackFired` | 0.35 s | P1 | `[PREFIJO] small fire dart launch, warm airy whoosh with a cute flame pop` + Fire |
| `embertail_flame_impact` | impacto proyectil | 0.3 s | P1 | `[PREFIJO] tiny fire splat impact, soft sizzle pop with a candy crackle` + Fire |
| `embertail_flameblast_channel` | channel 0.5 s antes de Flameblast | 0.5 s | P2 | `[PREFIJO] brief fire charge gathering, rising warm crackle winding up` + Fire |
| `embertail_death` | `EmbertailDeathBurst` | 1.0 s | P1 | `[PREFIJO] ember creature popping into sparks, soft firework fizzle, collectible vanish` + Fire |

### 6.2 Magmacrab (Fire — tank melee)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `magmacrab_melee` | melee @ 1.5u | 0.4 s | P1 | `[PREFIJO] heavy crab claw thump, wide cartoon smash with a soft muffled low end` + Fire |
| `magmacrab_ignite_charge` | glow 1 s antes de Ignite Burst | 1.0 s | P2 | `[PREFIJO] magma charge building up, deep warm rumble inflating into a ready pressure pop` + Fire |
| `magmacrab_ignite_burst` | `SkillExecuted` Ignite Burst | 0.8 s | P1 | `[PREFIJO] round AoE fire burst, soft cartoon boom with scattering embers and a knockback push` + Fire |
| `magmacrab_death` | `MagmacrabDeathBurst` | 1.0 s | P1 | `[PREFIJO] magma crab shell cracking and popping, warm shards scattering, cute defeat` + Fire |

### 6.3 Tidewhisper (Water — evasive ranged)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `tidewhisper_water_shoot` | proyectil agua lento | 0.4 s | P1 | `[PREFIJO] gentle water orb launch, bubbly whoosh, calm tone` + Water |
| `tidewhisper_water_impact` | impacto | 0.3 s | P1 | `[PREFIJO] soft water splash hit, light droplet sprinkle` + Water |
| `tidewhisper_healing_wave` | self-cast al recibir daño | 1.0 s | P2 | `[PREFIJO] self-heal water ripple pulse, restorative shimmering wave` + Water |
| `tidewhisper_flee_dash` | aumento velocidad huida | 0.4 s | P3 | `[PREFIJO] quick panicked splash dash away, fast aquatic zip` + Water |
| `tidewhisper_death` | `TidewhisperDeathBurst` | 1.0 s | P1 | `[PREFIJO] tall water spirit dissolving into mist droplets, gentle splash fade` + Water |

### 6.4 Krakenling (Water — aggressor melee)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `krakenling_melee` | ataque melee rápido | 0.35 s | P1 | `[PREFIJO] fast tentacle slap whack, wet cartoon smack` + Water |
| `krakenling_tentacles_channel` | channel 0.5 s | 0.5 s | P2 | `[PREFIJO] tentacles winding up from the ground, squelchy rope-pull charge` + Water |
| `krakenling_tentacles_grab` | Tentacles pull | 0.6 s | P1 | `[PREFIJO] tentacles lashing out and grabbing, suction splash with a rope tug` + Water |
| `krakenling_death` | `KrakenlingDeathBurst` | 1.0 s | P1 | `[PREFIJO] krakenling popping as orbiting droplets scatter outward, watery poof` + Water |

### 6.5 Stoneback (Earth — tank)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `stoneback_heavy_melee` | golpe pesado | 0.5 s | P1 | `[PREFIJO] heavy stone cube slam, deep cartoon thud with a light ground shake` + Earth |
| `stoneback_shield_proc` | Stone Shield pasivo — bloqueo sutil | 0.3 s | P3 | `[PREFIJO] rocky shield block clang, muted stone deflect ping` + Earth |
| `stoneback_footstep` | avance lento | 0.4 s | P3 | `[PREFIJO] slow heavy rock creature stomp, gravel crunch` + Earth |
| `stoneback_death` | `StonebackDeathBurst` | 1.0 s | P1 | `[PREFIJO] stone cube crumbling into pebbles, cute rock shatter scatter` + Earth |

### 6.6 Earthmaw (Earth — mini-boss)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `earthmaw_charge` | carga frontal corta | 0.6 s | P1 | `[PREFIJO] mini-boss ground charge rumble, escalating stone scrape` + Earth |
| `earthmaw_tremor_impact` | Tremor al impactar | 0.8 s | P1 | `[PREFIJO] ground shockwave stomp, circular stone ripple ending in a stun bonk` + Earth |
| `earthmaw_melee` | melee pesado | 0.45 s | P1 | `[PREFIJO] heavy earth jaw slam, deep muffled impact` + Earth |
| `earthmaw_death` | `EarthmawDeathBurst` | 1.2 s | P1 | `[PREFIJO] massive earth boss shattering into dust pillars, light mini-boss defeat fanfare` + Earth |

### 6.7 Zephyrine (Wind — evasive skirmisher)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `zephyrine_wind_dart` | `ZephyrineWindDart` | 0.3 s | P1 | `[PREFIJO] fast wind dart zip, airy whistling shot` + Wind |
| `zephyrine_wind_dash` | Wind Dash flank/dodge | 0.5 s | P1 | `[PREFIJO] evasive wind dash swoosh, quick lateral air slip` + Wind |
| `zephyrine_orbit_whoosh` | órbita a 8u | 0.5 s loop | P3 | `[PREFIJO] gentle circling wind flutter, light leaf rustle, seamless loop` + Wind |
| `zephyrine_death` | `ZephyrineDeathBurst` | 0.9 s | P1 | `[PREFIJO] wind creature dissolving into leaf sparkles, soft gust fade` + Wind |

### 6.8 Skyserpent (Wind — ranged patrol)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `skyserpent_lunge_charge` | carga en el suelo | 0.7 s | P1 | `[PREFIJO] serpent ground lunge wind-up, coiling air-pressure whoosh` + Wind |
| `skyserpent_lunge_impact` | impacto lunge | 0.4 s | P1 | `[PREFIJO] diving serpent head bonk, airy smack impact` + Wind |
| `skyserpent_tornado_defensive` | Tornado defensivo | 1.5 s | P2 | `[PREFIJO] small defensive tornado spinning up, gentle wind funnel swirl` + Wind |
| `skyserpent_dodge` | Wind Reflexes pasivo | 0.35 s | P2 | `[PREFIJO] serpent phase dodge whoosh, quick slip` + Wind |
| `skyserpent_death` | `SkyserpentDeathBurst` | 1.0 s | P1 | `[PREFIJO] serpent chain popping into wind ribbons, scattering whoosh` + Wind |

### 6.9 Voltspark (Lightning — erratic melee)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `voltspark_melee_spark` | melee spark | 0.3 s | P1 | `[PREFIJO] electric cube zap punch, bright crackling pop` + Lightning |
| `voltspark_chain_lightning` | Chain Lightning @ 6u | 0.7 s | P1 | `[PREFIJO] chain lightning arcing between targets, zappy cartoon bounces across up to three hops` + Lightning |
| `voltspark_zigzag_move` | movimiento errático | 0.3 s | P3 | `[PREFIJO] quick electric jitter blip, static flick` + Lightning |
| `voltspark_death` | `VoltsparkDeathBurst` | 0.8 s | P1 | `[PREFIJO] cube short-circuiting into a spark shower, cute electric fizzle` + Lightning |

### 6.10 Thunderhorn (Lightning — elite mini-boss)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `thunderhorn_stomp` | stomp lento | 0.5 s | P1 | `[PREFIJO] heavy horn stomp, deep thud with an electric after-crackle` + Lightning |
| `thunderhorn_charge_windup` | glow amarillo pre-Thunder Charge | 0.8 s | P1 | `[PREFIJO] elite thunder charge building up, rising electric hum and energy` + Lightning |
| `thunderhorn_thunder_charge` | dash + AoE blast | 1.0 s | P1 | `[PREFIJO] lightning bull dash whoosh ending in an electric AoE boom, epic cartoon` + Lightning |
| `thunderhorn_surplus_energy` | proc Surplus Energy (CD refund) | 0.35 s | P3 | `[PREFIJO] energy refund sparkle zap, quick positive electric ping` + Lightning |
| `thunderhorn_death` | `ThunderhornDeathBurst` | 1.2 s | P1 | `[PREFIJO] elite thunder boss defeat, big electric pop with a horn crumble, mini-boss sting` + Lightning |

### 6.11 Voidepup (Shadow — stalker)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `voidepup_bite` | mordisco ×2 | 0.3 s | P1 | `[PREFIJO] shadow pup quick bite chomp, muffled cute snap` + Shadow |
| `voidepup_dark_venom_apply` | Dark Venom melee | 0.5 s | P1 | `[PREFIJO] toxic venom splat applied, soft hiss with a bubble` + Shadow |
| `voidepup_dark_veil_invis` | invisibilidad 0.5 s | 0.6 s | P2 | `[PREFIJO] shadow veil shimmering and fading to invisible, soft wisp sucked inward` + Shadow |
| `voidepup_dark_veil_reappear` | reaparición tras kill | 0.4 s | P2 | `[PREFIJO] shadow creature popping back from the void, soft reverse wisp` + Shadow |
| `voidepup_sneak_move` | acecho sin línea de visión | 0.4 s | P3 | `[PREFIJO] sneaky shadow shuffle, muted soft footpad` + Shadow |
| `voidepup_death` | `VoidepupDeathBurst` | 0.9 s | P1 | `[PREFIJO] dark sphere imploding into floating motes, cute void pop` + Shadow |

### 6.12 Sunward (Light — boss support)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `sunward_beacon_ambient` | presencia pasiva del boss | 3 s loop | P2 | `[PREFIJO] gentle golden boss beacon hum, warm radiant pulse, seamless loop` + Light |
| `sunward_solar_blessing_cast` | Solar Blessing en aliados | 1.0 s | P1 | `[PREFIJO] solar blessing heal wave radiating outward, golden chime wash, supportive buff` + Light |
| `sunward_solar_blessing_tick` | regeneración aliados 1%/s | 0.25 s | P2 | `[PREFIJO] tiny solar regen tick ping, soft golden sparkle` + Light |
| `sunward_death` | `SunwardDeathBurst` | 1.5 s | P1 | `[PREFIJO] giant sun boss dissolving into a radiant burst, epic yet cozy, golden scatter` + Light |

---

## 7. Skills del jugador (39)

> **Nota:** Las passives "Always on" (Stone Shield, Cooldown Reduction, etc.) no necesitan SFX propios salvo un proc ocasional. Las marcadas con proc sí.

### 7.1 Fire

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `flameblast` | Flameblast | cast, projectile, impact, burn tick | **Cast:** `[PREFIJO] fire skill cast whoosh, quick flame gather pop` + Fire · **Projectile:** `[PREFIJO] fast fireball streaking through the air` + Fire · **Impact:** `[PREFIJO] fireball splat with a sizzle` + Fire · **Burn tick:** `[PREFIJO] tiny repeating fire crackle tick on the enemy` + Fire (0.2 s) |
| `ignite_burst` | Ignite Burst | charge, explosion, knockback | **Charge:** `[PREFIJO] ignite charge swelling, warm building pressure` + Fire · **Explosion:** `[PREFIJO] 3-meter AoE fire pop explosion, soft cartoon boom with an ember ring` + Fire · **Knockback:** `[PREFIJO] air-push whoosh from the explosion center` + Fire |
| `multi_fireball` | Multi Fireball | channel loop, shot repeat, cancel | **Channel:** `[PREFIJO] rapid-fire channel loop, repeated small flame pops about every half second, seamless 3s` + Fire · **Cancel:** `[PREFIJO] channel fizzling out as the player moves, deflating flame` + Fire |
| `firestorm` | Firestorm | dash whoosh, trail loop, trail ignite | **Dash:** `[PREFIJO] fire dash forward whoosh` + Fire · **Trail:** `[PREFIJO] burning ground trail crackle, soft seamless 2s loop` + Fire |
| `volcano` | Volcano | ground rumble, eruption, stun impact | **Rumble:** `[PREFIJO] volcano ground rumble charging underfoot` + Fire · **Eruption:** `[PREFIJO] volcano erupting in a fire geyser pillar, ending in a stun pop` + Fire |
| `pyroclasm` | Pyroclasm (Ultimate) | sequence charge, eruption ×6 | **Ult charge:** `[PREFIJO] ultimate pyroclasm charge braam, rising epic fire` + Fire · **Eruption each:** `[PREFIJO] random catastrophic eruption pop, deep warm boom scatter` + Fire (0.8 s, generar 2 variantes) |
| `ignite_crit` | Ignite Crit (passive) | crit accent fire | Reutilizar `slime_crit_hit` con capa: `[PREFIJO] fire critical sparkle accent overlay` + Fire |

### 7.2 Water

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `healing_wave` | Healing Wave | cast pulse, HoT tick loop | **Cast:** `[PREFIJO] healing wave ripple cast on self, watery shimmer` + Water · **HoT tick:** `[PREFIJO] gentle heal droplet tick every second, soft ping` + Water |
| `tentacles` | Tentacles | channel, grab, DoT tick | **Channel:** `[PREFIJO] water tentacles rising channel gurgle` + Water · **Grab:** `[PREFIJO] tentacles lashing grab-pull splash` + Water · **DoT tick:** `[PREFIJO] wet squeeze damage tick` + Water |
| `sea_vortex` | Sea Vortex | spawn, pull loop, center DoT | **Spawn:** `[PREFIJO] large whirlpool opening, deep water swirl suck` + Water · **Loop:** `[PREFIJO] whirlpool suction loop, bubbling swirl, seamless 4s` + Water |
| `tidal_wave` | Tidal Wave (Ultimate) | charge, wave crash, CC impact | **Charge:** `[PREFIJO] ultimate tidal wave distant roar building up` + Water · **Crash:** `[PREFIJO] massive cartoon tidal wave crashing sweep, heavy splash wall` + Water |
| `aquatic_agility` | Aquatic Agility (passive) | move buff ambient | P3: `[PREFIJO] subtle aquatic speed shimmer whoosh on sprint start` + Water |

### 7.3 Earth

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `tremor` | Tremor | shockwave, stun ring | **Shockwave:** `[PREFIJO] earth tremor shockwave ring expanding, stone ripple` + Earth · **Stun:** `[PREFIJO] ground stun impact bonk` + Earth |
| `tectonic_storm` | Tectonic Storm | leap, shockwave chain ×N | **Leap:** `[PREFIJO] massive earth leap launch rumble` + Earth · **Chain wave:** `[PREFIJO] chained shockwave cracking across the ground` + Earth |
| `stone_shield` | Stone Shield (passive) | shield proc | **Proc:** `[PREFIJO] stone shield activating clang, rocky barrier shimmer` + Earth |
| `tectonic_fortitude` | Tectonic Fortitude (passive) | — | Sin SFX (stat pasivo) |
| `cataclysm` | Cataclysm (Ultimate) | charge, pulse ×3, defense shred | **Charge:** `[PREFIJO] ultimate cataclysm earth charge, deep rumble` + Earth · **Pulse:** `[PREFIJO] earth shatter pulse boom, three-hit rhythm` + Earth |
| `volcano` | *(ver Fire)* | | |

### 7.4 Wind

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `wind_dash` | Wind Dash | dash whoosh, arrival | **Dash:** `[PREFIJO] wind dash forward swoosh covering 5 meters, airy zip` + Wind · **Land:** `[PREFIJO] soft wind landing puff` + Wind |
| `tornado` | Tornado | spawn, zone loop, pull tick | **Spawn:** `[PREFIJO] tornado funnel spinning up` + Wind · **Loop:** `[PREFIJO] orbiting tornado wind loop, spinning gust, seamless 4s` + Wind |
| `hurricane` | Hurricane (Ultimate) | storm charge, map-wide loop, slow debuff | **Charge:** `[PREFIJO] ultimate hurricane storm summon, rising wind braam` + Wind · **Loop:** `[PREFIJO] map-wide hurricane wind loop, layered gusts, seamless 8s` + Wind |
| `wind_reflexes` | Wind Reflexes (passive) | dodge proc | Reutilizar `slime_dodge` |

### 7.5 Lightning

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `chain_lightning` | Chain Lightning | cast, arc jump ×3, mini-stun | **Cast:** `[PREFIJO] chain lightning cast zap` + Lightning · **Arc:** `[PREFIJO] electric arc jumping between three enemies, crackling hops` + Lightning |
| `thunder_charge` | Thunder Charge | charge, dash, AoE blast | **Charge:** `[PREFIJO] thunder charge electric buildup` + Lightning · **Dash:** `[PREFIJO] lightning body dash streak` + Lightning · **Blast:** `[PREFIJO] thunder AoE finale boom zap` + Lightning |
| `electric_flash` | Electric Flash | teleport dash, chain on path | **Teleport:** `[PREFIJO] instant electric teleport flash zip` + Lightning · **Chain:** `[PREFIJO] lightning chain along the dash path, rapid zaps` + Lightning |
| `electric_tempest` | Electric Tempest | storm aura loop, heal tick, shock tick | **Aura loop:** `[PREFIJO] electric tempest aura loop, surrounding zap field, seamless 3s` + Lightning · **Heal tick:** `[PREFIJO] self-heal spark chime` + Lightning |
| `conduction` | Conduction (passive) | crit accent lightning | `[PREFIJO] lightning critical zap accent overlay` + Lightning |

### 7.6 Shadow

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `dark_venom` | Dark Venom | apply, DoT tick ×5s | **Apply:** `[PREFIJO] dark venom toxic splat bite` + Shadow · **DoT tick:** `[PREFIJO] poison bubble tick hiss` + Shadow |
| `toxic_embrace` | Toxic Embrace | zone spawn, pull, poison burst | **Spawn:** `[PREFIJO] toxic shadow zone opening with a misty hiss` + Shadow · **Pull:** `[PREFIJO] AoE shadow pull suction` + Shadow · **Poison:** `[PREFIJO] heavy poison cloud popping on trapped enemies` + Shadow |
| `dark_veil` | Dark Veil (passive) | invis proc on kill | Reutilizar `voidepup_dark_veil_invis` / `reappear` |
| `spectral_armor` | Spectral Armor (passive) | phase flicker every 1s | **Phase:** `[PREFIJO] brief spectral phase flicker, ghostly shimmer, 0.1s` + Shadow |

### 7.7 Light

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `solar_blessing` | Solar Blessing (passive) | regen tick | Reutilizar `sunward_solar_blessing_tick` |
| `radiant_heal` | Radiant Heal | big heal burst, regen buff | **Burst:** `[PREFIJO] large radiant heal burst, golden wash chime` + Light · **Buff:** `[PREFIJO] ongoing soft regen halo hum, 2s loop` + Light |
| `radiant_aura` | Radiant Aura (passive) | aura hum on marked enemies | **Aura:** `[PREFIJO] radiant debuff aura hum on enemy, soft golden buzz, 2s loop` + Light |

### 7.8 Neutral / híbridos

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `bloodthirst` | Bloodthirst (passive) | lifesteal heal tick | **Lifesteal:** `[PREFIJO] life-steal heal tick, soft warm absorbing sparkle` |
| `essence_magnet` | Essence Magnet (passive) | magnet pull on loot | **Magnet:** `[PREFIJO] loot magnet pull whoosh, items drawn inward` |
| `elemental_mastery` | Elemental Mastery (passive) | weakness hit accent | Reutilizar `creature_hit_super_effective` |
| `cooldown_reduction` | Cooldown Reduction (passive) | — | Sin SFX |
| `surplus_energy` | Surplus Energy (passive) | CD refund proc | Reutilizar `thunderhorn_surplus_energy` |
| `firestorm` | *(ver Fire)* | | |
| `apocalypse` | Apocalypse (Ultimate) | combo sequence fire+water+earth | **Charge:** `[PREFIJO] ultimate apocalypse tri-element charge, epic rising braam` · **Fire hit:** + Fire · **Water hit:** + Water · **Earth hit:** + Earth · **Finale:** `[PREFIJO] apocalypse tri-element finale detonation, layered cartoon cataclysm` |

---

## 8. Estados de combate (cross-cutting)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `dot_burn_tick` | `BurnDotView` / `DotStatusLogic` | 0.2 s | P1 | `[PREFIJO] tiny fire DoT crackle tick on enemy` + Fire |
| `dot_venom_tick` | `DarkVenomDotView` | 0.2 s | P1 | `[PREFIJO] tiny poison DoT bubble pop` + Shadow |
| `dot_tentacles_tick` | `TentaclesDotView` | 0.2 s | P1 | `[PREFIJO] wet tentacle squeeze tick` + Water |
| `heal_generic` | `IHealable.Heal` | 0.3 s | P1 | `[PREFIJO] generic heal sparkle chime` + Light |
| `knockback_impact` | knockback landing | 0.3 s | P2 | `[PREFIJO] body landing on the ground after knockback, soft thud` |
| `pull_suction` | pull continuo | 0.4 s | P2 | `[PREFIJO] continuous magical pull suction whoosh` |
| `stun_impact` | stun apply | 0.5 s | P1 | `[PREFIJO] stun bonk with cartoon stars` |
| `skill_cast_generic` | `SkillExecutor.Cast` fallback | 0.4 s | P0 | `[PREFIJO] generic skill cast whoosh, magical release` |
| `skill_impact_generic` | `SkillImpactVfx` | 0.35 s | P0 | `[PREFIJO] generic skill hit impact sparkle, element-neutral pop` |
| `skill_impact_fire` | SkillImpactVfx fire | 0.35 s | P1 | `[PREFIJO] generic skill hit impact pop` + Fire |
| `skill_impact_water` | SkillImpactVfx water | 0.35 s | P1 | `[PREFIJO] generic skill hit impact pop` + Water |
| `skill_impact_earth` | SkillImpactVfx earth | 0.35 s | P1 | `[PREFIJO] generic skill hit impact pop` + Earth |
| `skill_impact_wind` | SkillImpactVfx wind | 0.35 s | P1 | `[PREFIJO] generic skill hit impact pop` + Wind |
| `skill_impact_lightning` | SkillImpactVfx lightning | 0.35 s | P1 | `[PREFIJO] generic skill hit impact pop` + Lightning |
| `skill_impact_shadow` | SkillImpactVfx shadow | 0.35 s | P1 | `[PREFIJO] generic skill hit impact pop` + Shadow |
| `skill_impact_light` | SkillImpactVfx light | 0.35 s | P1 | `[PREFIJO] generic skill hit impact pop` + Light |

---

## 9. Loot, economía y progresión en run

| ID | Trigger (código) | Duración | P | Prompt |
|----|------------------|----------|---|--------|
| `loot_orb_spawn` | `LootDropper.DropForDefinition` | 0.4 s | P0 | `[PREFIJO] loot orb popping out of a defeated enemy, magical item-appear sparkle` |
| `loot_magnet_pull` | `LootPickup` — dentro de attract range | 0.5 s loop | P1 | `[PREFIJO] loot orb magnet pull whoosh toward the player, short seamless loop` |
| `loot_pickup_gold` | `LootCollectedEvent` Gold | 0.3 s | P0 | `[PREFIJO] gold coin pickup jingle, bright coin clink, satisfying mobile pickup` |
| `loot_pickup_gem` | Gem | 0.35 s | P1 | `[PREFIJO] gem crystal pickup chime, sparkly ping` |
| `loot_pickup_fusionite` | Fusionite | 0.35 s | P1 | `[PREFIJO] fusionite crystal pickup, fusion energy blip` |
| `loot_pickup_essence` | Essence | 0.3 s | P1 | `[PREFIJO] essence motes absorbing into the slime, soft sweet suck sparkle` |
| `loot_pickup_pure_skill` | `PureSkillCollectedEvent` | 0.6 s | P0 | `[PREFIJO] rare pure-skill orb pickup fanfare sting, collectible reveal chime, lightly epic` |
| `loot_near_miss` | `NearMissEvent` | 0.5 s | P2 | `[PREFIJO] near-miss almost-got-it blip, cute wah-wah disappointment, gentle` |
| `fusion_complete` | `FusionCompletedEvent` + `FusionSuccessVfx` | 1.2 s | P1 | `[PREFIJO] fusion success burst, merging sparkle explosion, a new skill is born` |
| `skill_granted` | `SkillGrantedEvent` | 0.5 s | P2 | `[PREFIJO] new skill acquired sting, positive unlock chime` |
| `skill_tier_up` | `SkillTierUpgradedEvent` | 0.6 s | P2 | `[PREFIJO] skill tier upgrade power-up sting, ascending sparkle` |
| `skill_recycled` | `SkillRecycledEvent` | 0.4 s | P3 | `[PREFIJO] skill recycle dissolve, soft whoosh into essence` |
| `wall_hit` | `DPSWall.TakeDamage` + `WallHitFeedback` | 0.35 s | P0 | `[PREFIJO] DPS wall hit crumble tick, stone barrier chip, rhythmic damage` |
| `wall_hit_weak` | hit con debilidad elemental 2× | 0.4 s | P1 | `[PREFIJO] super-effective wall hit, extra crack crunch, brighter` |
| `wall_break` | `WallBrokenEvent` + `OnWallBrokenVisual` | 1.5 s | P0 | `[PREFIJO] DPS wall shattering breakthrough, gate-unlock burst, triumphant stone collapse` |
| `wall_break_gold_rain` | gold grant al romper muro | 0.8 s | P2 | `[PREFIJO] coin shower after the wall breaks, cascading gold jingles` |
| `zone_enter` | `Zone.OnTriggerEnter` / `Zone.Activate` | 1.0 s | P1 | `[PREFIJO] biome zone-enter transition whoosh, new-area discovery sting` |
| `zone_clear` | `ZoneClearedEvent` | 1.5 s | P0 | `[PREFIJO] zone cleared victory fanfare, short cozy mobile RPG celebration` |
| `run_start` | `RunStartedEvent` / `RunSessionManager` | 0.8 s | P1 | `[PREFIJO] run-start adventure sting, upbeat expedition begin` |
| `run_end_victory` | `RunEndedEvent` — win | 1.5 s | P1 | `[PREFIJO] run complete victory fanfare, warm triumphant and cozy` |
| `run_end_defeat` | `PlayerDiedEvent` | 1.0 s | P1 | `[PREFIJO] gentle run-defeat sting, soft mellow descending tone` |
| `player_death` | (mismo evento, capa adicional) | — | P0 | Reutilizar `slime_death` + `run_end_defeat` |

---

## 10. Ambientes de bioma (loops — NO música)

Generados con `BiomeAmbientVfxDirector` — ráfagas cada 4–16 s. Necesitas **loop base** + **one-shots de ráfaga**.

> **Consejo de producción:** para los loops base genera ~10–30 s con `loop=true` y `prompt_influence` bajo (0.3–0.5) para textura natural; los bursts son one-shots con influence medio.

| ID | Bioma | Duración | P | Prompt |
|----|-------|----------|---|--------|
| `ambient_forest_loop` | Forest (índice 0) | 15 s loop | P1 | `[PREFIJO] cozy forest ambient loop, gentle rustling leaves and distant birds, soft wind, bright and warm, seamless loop` |
| `ambient_forest_burst_wind` | Forest burst | 2 s | P2 | `[PREFIJO] forest wind gust through leaves, quick whoosh rustle` |
| `ambient_forest_burst_dust` | Forest burst | 1.5 s | P3 | `[PREFIJO] light pollen dust puff in a sunny forest` |
| `ambient_desert_loop` | Desert (índice 1) | 15 s loop | P1 | `[PREFIJO] cozy cartoon desert ambient loop, warm dry breeze, soft distant sand hiss, calm and open, seamless loop` |
| `ambient_desert_burst_gust` | Desert burst | 2 s | P2 | `[PREFIJO] sand gust whoosh across the desert floor, playful dust swirl` |
| `ambient_desert_burst_haze` | Desert burst | 2 s | P3 | `[PREFIJO] heat-shimmer wavering tone, subtle airy wobble` |
| `ambient_snow_loop` | Snow (índice 2) | 15 s loop | P1 | `[PREFIJO] cozy snow biome ambient loop, soft wind and distant falling snow, calm cold sparkle, seamless loop` |
| `ambient_snow_burst_wind` | Snow burst | 2 s | P2 | `[PREFIJO] cold wind gust over a snow field, crisp whoosh` |
| `ambient_snow_burst_flurry` | Snow burst | 1.5 s | P3 | `[PREFIJO] brief snow flurry sprinkle passing overhead` |

---

## 11. Rareza de loot (capas opcionales sobre spawn/pickup)

| Rarity | Color | SFX extra al spawn |
|--------|-------|-------------------|
| Common | `#B0B8D0` | Base `loot_orb_spawn` |
| Uncommon | `#76E39B` | `[PREFIJO] uncommon loot soft pulse on spawn` |
| Rare | `#7AA2FF` | `[PREFIJO] rare loot particle trail whoosh on spawn` |
| Epic | `#C79BFF` | `[PREFIJO] epic loot ground ring flash on spawn` |
| Legendary | `#FFCF5A` | `[PREFIJO] legendary loot bright chime burst on spawn, big screen-filling feel` |

---

## 12. Puntos de integración en código (para cuando implementes audio)

Suscripciones recomendadas en un futuro `AudioBridge` (Bootstrap):

| Evento | Archivo |
|--------|---------|
| `SkillUsedEvent` | `Core/Events/GameEventTypes.cs` |
| `CreatureKilledEvent` | idem |
| `LootCollectedEvent` / `PureSkillCollectedEvent` | idem |
| `WallBrokenEvent` / `ZoneClearedEvent` | idem |
| `RunStartedEvent` / `RunEndedEvent` / `PlayerDiedEvent` | idem |
| `FusionCompletedEvent` | idem |
| `NearMissEvent` | idem |
| `LevelUpEvent` / `XPGainedEvent` | idem |
| `PlayerDamageDealtEvent` | idem (capa de impacto) |

Eventos directos en componentes:

| Componente | Evento |
|------------|--------|
| `SlimeMeleeAttack` | `MeleeAttackFired` |
| `SlimeRangedAttack` | `AttackFired` |
| `*Controller` (criaturas) | `BasicAttackFired`, `SkillChannelStarted`, `SkillExecuted` |
| `DPSWall` | `OnWallBrokenVisual`, `TakeDamage` |
| `*DeathBurst` | llamado desde `*View.cs` al morir |

**Volumen:** leer `SaveData.Settings.SfxVolume` / PlayerPrefs `settings.sfx_volume`.

---

## 13. Orden de producción recomendado

### Fase 1 — P0 (~35 clips)
Slime combat básico, hits genéricos, muerte slime, loot core (spawn + gold + pure skill), muro hit/break, zone clear, skill cast/impact genéricos, creature hit/death genéricos.

### Fase 2 — P1 (~60 clips)
12 muertes de criaturas, proyectiles/ataques principales, skills activas más usadas (Flameblast, Chain Lightning, Wind Dash, Tremor, Dark Venom), ambient loops ×3, run start/end.

### Fase 3 — P2 (~70 clips)
Resto de skills, passives con proc, near miss, fusion, ráfagas de bioma, variantes elemental impact, mini-boss attacks.

### Fase 4 — P3 (~40 clips)
Patrol, passives silenciosos, ticks redundantes, variantes de rareza, polish de movimiento.

---

## 14. Convención de nombres de archivo para Unity

```
Assets/_Project/Audio/SFX/
├── Player/
│   ├── slime_melee_hit.wav
│   └── ...
├── Creatures/
│   ├── embertail/
│   │   ├── embertail_flame_shoot.wav
│   │   └── embertail_death.wav
│   └── ...
├── Skills/
│   ├── fire/
│   │   ├── flameblast_cast.wav
│   │   └── flameblast_impact.wav
│   └── ...
├── Loot/
├── World/
├── Ambient/
└── Shared/
    ├── skill_cast_generic.wav
    └── creature_hit_generic.wav
```

Formato: **WAV mono** para SFX cortos (ahorra memoria en mobile). Estéreo solo para ultimates/ambientes. El WAV de ElevenLabs sale a **48 kHz**; al importar a Unity puedes dejar que el importador lo recodifique (Vorbis/ADPCM) y forzar mono en los SFX cortos.

---

## 15. Checklist de conteo

| Categoría | Clips listados |
|-----------|----------------|
| Jugador / Slime | 15 |
| Combate genérico criaturas | 10 |
| Criaturas (12 × ~4 avg) | ~48 |
| Skills jugador | ~85 (casts, impacts, loops, ticks) |
| Estados cross-cutting | 16 |
| Loot / mundo / progresión | 22 |
| Ambientes bioma | 9 |
| Rareza loot (opcional) | 4 |
| **Total aproximado** | **~209** |

---

## 16. Notas finales

1. **UI excluida** — botones, fusion lab UI, HUD, settings, toasts: cubiertos por tu asset.
2. **Música excluida** — esta guía es solo SFX y ambient loops. ElevenLabs también genera música (Music API), pero conviene otra pasada.
3. **Reutilización inteligente** — muchos prompts comparten capas (crit, dodge, DoT tick). Genera 2–3 variantes por ID para evitar repetición (`_01`, `_02`).
4. **Mix mobile** — mantener transientes suaves; evitar sub-bass &lt; 80 Hz en altavoz de móvil (pedir "smooth rounded low end", no "deep cinematic sub-bass").
5. **A/B en ElevenLabs** — el motor genera varias variantes por prompt; genera 3 candidatos por clip P0/P1 y elige el más "jugoso".
6. **Estado actual del proyecto** — F15 Audio System está **pending** en `slime_evolve_master_guide.html`; no hay `SoundManager` ni clips en `_Project`.

---

*Generado a partir de auditoría de `Assets/_Project/`, `skills.csv`, `creatures.csv`, `GAME_CONTEXT.md`, `ART_BIBLE.md` y la documentación oficial de ElevenLabs Sound Effects (prompting guide + API reference).*
