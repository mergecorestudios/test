# Slime Evolve — Guía de efectos de sonido para ElevenLabs (v3, prompts afinados para mezcla)

**Proyecto:** Slime Merge Evolve (Merge Conquest)  
**Fecha:** 23 jun 2026  
**Alcance:** Todo el gameplay audiovisual **excepto UI** (ya cubierto con asset comprado)  
**Estado del código:** No hay audio de gameplay implementado — solo `SfxVolume` en ajustes/guardado. Todo lo listado aquí es **nuevo trabajo**.

> **Cambios de la v3 (a partir de feedback de generación real):**
> 1. **Menos chillón / apto para superposición.** Los SFX de combate (hits, disparos, impactos) suenan muchas veces a la vez; ahora se piden `soft, rounded, warm low-mid, gentle high end`. El brillo (`sparkle, chime, bright`) se reserva para sonidos que suenan **aislados** (loot, level-up, fusión, victoria).
> 2. **One-shots realmente cortos y de un solo golpe.** Hits, disparos y ticks ahora piden `single short one-shot, one clean transient, quick decay`. Se eliminaron las secuencias de dos partes ("X followed by Y") en sonidos que deben sonar una sola vez.
> 3. **Duraciones recalibradas por propósito.** Dashes/dodges cortos (0.2–0.35 s), casts medios, **ultimates con charge largo (2.5–3.5 s) + finale amplio (1.5–2.5 s)**, muertes y mini-bosses con más cuerpo.
>
> Versiones previas: v1 (original), v2 (sin marcas/negaciones/colores), v3 (esta: mezcla + arquetipos de duración).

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

**Estilo visual (fuente de verdad):** **Cozy-Candy Chibi-Threat** — low-poly dulce, chibi amenazante, sin gore, feedback jugoso. *(Nombre de estilo para el equipo, no para el prompt.)*

---

## 2. Cómo usar ElevenLabs para este juego

### 2.1 Modelo y parámetros recomendados

| Parámetro | Valor recomendado | Cuándo |
|-----------|-------------------|--------|
| **model_id** | `eleven_text_to_sound_v2` (opcional; si se omite usa el último modelo SFX) | Siempre |
| **prompt_influence** | `0.55–0.70` | One-shots de combate — sigue el texto pero deja que el motor redondee el sonido (evita el exceso "robótico" y agudo de influence muy alto) |
| **prompt_influence** | `0.30–0.45` | Ambientes, loops y colas orgánicas | 
| **duration_seconds** | Explícito por clip (ver §2.7). Rango `0.1–30 s`. **Especifícalo siempre en one-shots** para que no se alarguen | One-shots y loops |
| **loop** | `true` | Ambientes de bioma, zonas persistentes (tornado, vórtice), magnet pull | 
| **output_format** | `mp3_44100_128` para entrega; el **WAV de ElevenLabs sale a 48 kHz** (remuestrear a 44.1 kHz al importar a Unity si se desea) | Importar a Unity como `.wav`/`.ogg` |

> **Por qué bajamos `prompt_influence`:** con influence muy alto (0.8+) el motor intenta clavar cada palabra y tiende a generar transitorios duros y agudos brillantes. En `0.55–0.70`, sumado a descriptores `soft/rounded/warm`, obtienes el carácter cartoon pero con cuerpo y sin estridencia. Si un clip sale **largo o con varios golpes**, baja la `duration_seconds` y añade `single short, one transient, quick decay` (ya incluido en los prompts).

### 2.2 Fórmula de prompt (4 elementos)

1. **Cardinalidad + duración** — `single short one-shot` / `seamless loop`. Es lo primero porque arregla el problema de clips largos o con varios golpes.
2. **Fuente / evento** — qué produce el sonido, con onomatopeya/material renderizable (*squelch, pop, thud, whoosh, crackle*).
3. **Perspectiva acústica** — seco y cercano, sin reverb cinematográfica; mezclado para altavoz de móvil.
4. **Carácter acústico (apto para mezcla)** — `soft, rounded, warm low-mid, gentle high end`; brillo solo si suena aislado.

> **Orden recomendado:** primero la cardinalidad/duración y el evento; el color de estilo al final. El motor pondera más lo que aparece antes.

### 2.3 Prefijo de estilo global (copiar en todos los prompts → `[PREFIJO]`)

```
Stylized cartoon mobile game sound effect, soft rounded warm tone, gentle smooth high end that stays pleasant when many sounds play at once, dry and close, mixed for a small phone speaker, 
```

*Por qué cambió respecto a v2:* se reforzó la suavidad y el comportamiento en mezcla (`stays pleasant when many sounds play at once`), que es justo el problema de los SFX de combate superpuestos. La cardinalidad (`single short` / `seamless loop`) va por clip, no en el prefijo, porque los loops no son one-shots.

### 2.4 Sufijos por elemento (añadir según skill/criatura → `+ Elemento`)

| Elemento | Sufijo de color sonoro (apto para mezcla) |
|----------|------------------------|
| **Fire** | warm crackle, soft airy whoosh, rounded candy-pop, smooth low end |
| **Water** | soft bubbly splash, gentle liquid blub, mellow droplet plop |
| **Earth** | deep rounded thud, soft gravel rumble, muffled low end |
| **Wind** | airy swoosh, soft leaf flutter, gentle low whistle |
| **Lightning** | soft electric zap, gentle crackle, warm rounded spark |
| **Shadow** | muffled airy hiss, soft whooshing wisp, gentle low shimmer |
| **Light** | warm golden chime, soft radiant glow, gentle shimmer |
| **Neutral** | soft gelatin squelch, springy jelly bounce |

*Cambio v3:* se bajó el brillo de Lightning (`bright zap` → `soft electric zap, warm rounded spark`), Water (`droplet sparkle` → `mellow droplet plop`) y Light (`radiant ping` → `soft radiant glow`) para que no resulten chillones al repetirse.

### 2.5 Cómo describir el carácter (en positivo, anti-chillón)

ElevenLabs Sound Effects **no tiene prompt negativo**: escribir "not shrill", "no gore" puede invocar el concepto. Describe lo que **sí** quieres:

| En vez de… | Escribe… |
|------------|----------|
| sonido chillón / agudo | `soft, rounded, warm low-mid body, gentle smooth high end` |
| "no gore, no realism" | `stylized cartoon, soft and bouncy` |
| "not scary / not horror" | `cute, gentle, friendly` |
| "bright sparkle pop" (en combate) | `soft rounded pop, warm` |
| brillo solo permitido en | loot pickup, level-up, fusión, zone/run victory (suenan aislados) |

### 2.6 Principios de prompting (guía oficial ElevenLabs)

1. **Específico y conciso.** Describir el evento real supera a adjetivos abstractos o de marca.
2. **Terminología de audio:** *impact, whoosh, ambience, one-shot, loop, braam, glitch, drone*.
3. **Secuencias solo cuando hay varias fases reales** (charges/ultimates): `wind-up rising ..., ending in ...`. En hits/disparos, **un solo evento**.
4. **Sin negaciones** (§2.5).
5. **Orden:** cardinalidad/duración → evento → color.
6. **`duration_seconds` explícito** en one-shots para que no se alarguen.

### 2.7 Arquetipos y duración por tipo (para que el sonido "preste su propósito")

| Tipo | Duración objetivo | Carácter del prompt |
|------|-------------------|---------------------|
| Impacto / hit | **0.15–0.22 s** | `single short ... one soft thud/pop, quick decay` |
| Disparo / swing | **0.18–0.25 s** | `single short ... one whoosh/pop, dry, no tail` |
| Dash / dodge / blink | **0.20–0.35 s** | `single short ... one quick whoosh/slip` |
| Tick (DoT / heal / xp) | **0.18–0.25 s** | `single short ... one soft blip, quiet` |
| Cast de skill | **0.30–0.50 s** | `single short ... one gather + release` |
| Channel / aura | **2–4 s loop** | `seamless loop, soft, low volume` |
| Muerte criatura normal | **0.8–1.0 s** | `soft poof / deflate away` |
| Muerte mini-boss / boss | **1.2–1.8 s** | `collapse with low body, gentle defeat` |
| Charge de ultimate | **2.5–3.5 s** | `long slow rising braam build` |
| Finale de ultimate | **1.5–2.5 s** | `big rounded detonation, soft low end` |
| Loops ambiente / zona | **8–30 s, loop=true** | `gentle background texture, low volume` |

> **Regla de oro contra el "chillón":** todo lo que se dispara repetido o en simultáneo (hits, disparos, ticks, super-effective, crit) va `soft / rounded / warm`, volumen bajo, un solo transitorio. El brillo y los `chime/sparkle` quedan para eventos que suenan **solos** (recompensas, fanfarrias).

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
| `slime_footstep_loop` | `SlimePlayerAnimator` — Walk | 2 s loop | P1 | `[PREFIJO] seamless loop of soft muffled gelatin footsteps on grass, gentle low squelch steps, calm steady rhythm, low volume background` |
| `slime_melee_swing` | `SlimeMeleeAttack.MeleeAttackFired` | 0.2 s | P0 | `[PREFIJO] single short slime whip swing, one soft gelatin air whoosh, quick and light, no tail` |
| `slime_melee_hit` | impacto melee genérico | 0.2 s | P0 | `[PREFIJO] single short slime punch impact, one soft squishy low thud, quick decay` |
| `slime_ranged_shoot` | `SlimeRangedAttack.AttackFired` | 0.2 s | P0 | `[PREFIJO] single short slime blob launch, one soft wet pop, dry and quick` |
| `slime_projectile_travel` | `SlimeRangedProjectileView` | 0.5 s loop | P1 | `[PREFIJO] small gelatin orb flying, soft low bubbly whoosh, seamless loop fragment, quiet` |
| `slime_projectile_hit` | impacto proyectil slime | 0.18 s | P0 | `[PREFIJO] single short slime splat, one soft wet plop, quick decay` |
| `slime_hurt` | `SlimeHealth` — daño recibido | 0.3 s | P0 | `[PREFIJO] single short cute slime hurt squeak, one soft low blip, gentle` |
| `slime_dodge` | `PassiveDodgeChanceLogic.TryDodge` / Wind Reflexes | 0.25 s | P1 | `[PREFIJO] single short evasive air whoosh, one quick soft slip aside` |
| `slime_death` | `SlimeDeathPresentation` → `SlimeDeathBurst` | 1.0 s | P0 | `[PREFIJO] slime hero softly deflating and popping away into a gentle puff, mellow low defeat, warm not harsh` |
| `slime_knockback` | `SlimePlayerDamageable` — knockback | 0.3 s | P2 | `[PREFIJO] single short soft body skid on ground, one gentle muffled slide` |
| `slime_stun` | stun aplicado al jugador | 0.5 s | P2 | `[PREFIJO] soft dizzy wobble tone with mellow twinkle, gentle disoriented, low` |
| `slime_heal_tick` | HoT / `IHealable.Heal` en jugador | 0.25 s | P1 | `[PREFIJO] single short soft heal ping, one warm gentle blip, quiet` |
| `slime_crit_hit` | `PlayerCritUtility.ApplyCrit` | 0.22 s | P1 | `[PREFIJO] single short critical hit accent, one quick warm pop with a touch of brightness layered on the impact, satisfying but smooth` |
| `slime_level_up` | `LevelUpEvent` | 1.2 s | P2 | `[PREFIJO] short warm level-up fanfare, gentle ascending chime, cozy and rounded (plays alone, brightness ok)` |
| `slime_xp_gain` | `XPGainedEvent` (sutil) | 0.2 s | P3 | `[PREFIJO] single short soft xp tick, one quiet warm blip` |

---

## 5. Combate genérico (criaturas)

| ID | Trigger | Duración | Prioridad | Prompt ElevenLabs |
|----|---------|----------|-----------|-------------------|
| `creature_spawn` | `CreatureSpawner` — aparición | 0.4 s | P1 | `[PREFIJO] single short creature pop-in, one soft poof with a gentle low shimmer` |
| `creature_hit_generic` | `CreatureHitFeedback` / `CreatureDamageFlashView` | 0.18 s | P0 | `[PREFIJO] single short creature hit, one soft muffled thud, quick decay, low and gentle` |
| `creature_hit_super_effective` | `CreatureCombat` — multiplicador elemental fuerte | 0.25 s | P1 | `[PREFIJO] single short super-effective hit accent, one quick warm crunch pop, satisfying but smooth, not shrill bright` |
| `creature_death_generic` | `CreatureKilledEvent` (capa base bajo burst específico) | 0.5 s | P0 | `[PREFIJO] short cute enemy poof away, soft dissolving pop, gentle mellow tone` |
| `creature_knockback` | `IKnockbackable.ApplyKnockback` | 0.25 s | P2 | `[PREFIJO] single short body shove skid, one soft muffled slide` |
| `creature_pull` | `IPullable` — succión | 0.45 s | P2 | `[PREFIJO] soft magical suction pull whoosh toward center, gentle low vacuum tug` |
| `creature_stun_apply` | `StunStatusBehaviour` | 0.4 s | P1 | `[PREFIJO] single short stun bonk, one soft mellow bell with gentle stars` |
| `creature_stun_loop` | stun activo (opcional loop corto) | 1.5 s loop | P3 | `[PREFIJO] subtle low dizzy wobble loop, muffled gentle confusion, quiet seamless` |
| `creature_patrol_shuffle` | `CreatureDormantPatrol` | 0.3 s | P3 | `[PREFIJO] single short idle shuffle step, one soft pebble scrape, quiet` |
| `creature_aggro_alert` | criatura detecta al jugador | 0.3 s | P2 | `[PREFIJO] single short soft alert chirp, one gentle notice blip, mild menace` |

---

## 6. Criaturas — ataques, skills y muertes (12)

### 6.1 Embertail (Fire — ranged skirmisher)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `embertail_flame_shoot` | `EmbertailFlameProjectile` / `BasicAttackFired` | 0.2 s | P1 | `[PREFIJO] single short fire dart launch, one soft warm whoosh pop, quick` + Fire |
| `embertail_flame_impact` | impacto proyectil | 0.18 s | P1 | `[PREFIJO] single short fire splat, one soft sizzle plop, quick decay` + Fire |
| `embertail_flameblast_channel` | channel 0.5 s antes de Flameblast | 0.5 s | P2 | `[PREFIJO] brief fire charge gather, soft rising warm crackle wind-up` + Fire |
| `embertail_death` | `EmbertailDeathBurst` | 0.9 s | P1 | `[PREFIJO] ember creature softly popping into sparks, gentle warm fizzle away` + Fire |

### 6.2 Magmacrab (Fire — tank melee)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `magmacrab_melee` | melee @ 1.5u | 0.25 s | P1 | `[PREFIJO] single short heavy crab claw thump, one soft muffled smash, deep and rounded` + Fire |
| `magmacrab_ignite_charge` | glow 1 s antes de Ignite Burst | 1.0 s | P2 | `[PREFIJO] magma charge building up, deep soft warm rumble swelling, low pressure` + Fire |
| `magmacrab_ignite_burst` | `SkillExecuted` Ignite Burst | 0.6 s | P1 | `[PREFIJO] short round AoE fire burst, one soft cartoon boom with low rounded body and gentle ember scatter` + Fire |
| `magmacrab_death` | `MagmacrabDeathBurst` | 0.9 s | P1 | `[PREFIJO] magma crab shell softly cracking apart, warm muffled shards, gentle defeat` + Fire |

### 6.3 Tidewhisper (Water — evasive ranged)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `tidewhisper_water_shoot` | proyectil agua lento | 0.2 s | P1 | `[PREFIJO] single short water orb launch, one soft bubbly pop, calm` + Water |
| `tidewhisper_water_impact` | impacto | 0.18 s | P1 | `[PREFIJO] single short water splash hit, one soft droplet plop` + Water |
| `tidewhisper_healing_wave` | self-cast al recibir daño | 1.0 s | P2 | `[PREFIJO] soft self-heal water ripple pulse, gentle restorative wash` + Water |
| `tidewhisper_flee_dash` | aumento velocidad huida | 0.3 s | P3 | `[PREFIJO] single short panicked splash dash, one quick soft aquatic zip` + Water |
| `tidewhisper_death` | `TidewhisperDeathBurst` | 1.0 s | P1 | `[PREFIJO] tall water spirit softly dissolving into mist, gentle splash fade` + Water |

### 6.4 Krakenling (Water — aggressor melee)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `krakenling_melee` | ataque melee rápido | 0.2 s | P1 | `[PREFIJO] single short tentacle slap, one soft wet smack, quick` + Water |
| `krakenling_tentacles_channel` | channel 0.5 s | 0.5 s | P2 | `[PREFIJO] tentacles winding up from ground, soft squelchy rope-pull charge` + Water |
| `krakenling_tentacles_grab` | Tentacles pull | 0.5 s | P1 | `[PREFIJO] tentacles grabbing pull, soft suction splash with rope tug` + Water |
| `krakenling_death` | `KrakenlingDeathBurst` | 0.9 s | P1 | `[PREFIJO] krakenling softly popping as droplets scatter, gentle watery poof` + Water |

### 6.5 Stoneback (Earth — tank)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `stoneback_heavy_melee` | golpe pesado | 0.3 s | P1 | `[PREFIJO] single short heavy stone slam, one deep soft thud, rounded low end` + Earth |
| `stoneback_shield_proc` | Stone Shield pasivo — bloqueo sutil | 0.25 s | P3 | `[PREFIJO] single short rocky shield block, one soft muffled stone clunk` + Earth |
| `stoneback_footstep` | avance lento | 0.35 s | P3 | `[PREFIJO] single short heavy rock stomp, one soft gravel crunch` + Earth |
| `stoneback_death` | `StonebackDeathBurst` | 1.0 s | P1 | `[PREFIJO] stone cube softly crumbling into pebbles, gentle rock scatter` + Earth |

### 6.6 Earthmaw (Earth — mini-boss)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `earthmaw_charge` | carga frontal corta | 0.6 s | P1 | `[PREFIJO] mini-boss ground charge rumble, soft escalating stone scrape, low` + Earth |
| `earthmaw_tremor_impact` | Tremor al impactar | 0.6 s | P1 | `[PREFIJO] single short ground shockwave stomp, one deep soft thud with a low ripple` + Earth |
| `earthmaw_melee` | melee pesado | 0.3 s | P1 | `[PREFIJO] single short earth jaw slam, one deep muffled impact` + Earth |
| `earthmaw_death` | `EarthmawDeathBurst` | 1.4 s | P1 | `[PREFIJO] massive earth boss softly shattering into dust, low rounded mini-boss defeat` + Earth |

### 6.7 Zephyrine (Wind — evasive skirmisher)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `zephyrine_wind_dart` | `ZephyrineWindDart` | 0.18 s | P1 | `[PREFIJO] single short wind dart zip, one soft airy whistle shot, quick` + Wind |
| `zephyrine_wind_dash` | Wind Dash flank/dodge | 0.3 s | P1 | `[PREFIJO] single short wind dash whoosh, one quick airy slip` + Wind |
| `zephyrine_orbit_whoosh` | órbita a 8u | 0.5 s loop | P3 | `[PREFIJO] gentle circling wind flutter loop, soft leaf rustle, quiet seamless` + Wind |
| `zephyrine_death` | `ZephyrineDeathBurst` | 0.9 s | P1 | `[PREFIJO] wind creature softly dissolving into leaf swirls, gentle gust fade` + Wind |

### 6.8 Skyserpent (Wind — ranged patrol)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `skyserpent_lunge_charge` | carga en el suelo | 0.6 s | P1 | `[PREFIJO] serpent lunge wind-up, soft coiling air-pressure whoosh` + Wind |
| `skyserpent_lunge_impact` | impacto lunge | 0.22 s | P1 | `[PREFIJO] single short serpent head bonk, one soft airy smack` + Wind |
| `skyserpent_tornado_defensive` | Tornado defensivo | 1.5 s | P2 | `[PREFIJO] small defensive tornado spinning up, gentle airy funnel swirl, soft` + Wind |
| `skyserpent_dodge` | Wind Reflexes pasivo | 0.25 s | P2 | `[PREFIJO] single short phase dodge whoosh, one quick soft slip` + Wind |
| `skyserpent_death` | `SkyserpentDeathBurst` | 1.0 s | P1 | `[PREFIJO] serpent softly popping into wind ribbons, gentle scatter whoosh` + Wind |

### 6.9 Voltspark (Lightning — erratic melee)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `voltspark_melee_spark` | melee spark | 0.18 s | P1 | `[PREFIJO] single short electric zap punch, one soft warm crackle pop, quick` + Lightning |
| `voltspark_chain_lightning` | Chain Lightning @ 6u | 0.6 s | P1 | `[PREFIJO] chain lightning hopping between targets, soft zappy bounces, three gentle hops` + Lightning |
| `voltspark_zigzag_move` | movimiento errático | 0.2 s | P3 | `[PREFIJO] single short electric jitter blip, one soft static flick` + Lightning |
| `voltspark_death` | `VoltsparkDeathBurst` | 0.8 s | P1 | `[PREFIJO] cube softly short-circuiting into spark fizz, gentle electric pop` + Lightning |

### 6.10 Thunderhorn (Lightning — elite mini-boss)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `thunderhorn_stomp` | stomp lento | 0.4 s | P1 | `[PREFIJO] single short heavy horn stomp, one deep soft thud with a mellow crackle tail` + Lightning |
| `thunderhorn_charge_windup` | glow amarillo pre-Thunder Charge | 0.9 s | P1 | `[PREFIJO] elite thunder charge building, soft rising electric hum` + Lightning |
| `thunderhorn_thunder_charge` | dash + AoE blast | 1.0 s | P1 | `[PREFIJO] lightning bull dash whoosh ending in a soft electric boom, big but rounded` + Lightning |
| `thunderhorn_surplus_energy` | proc Surplus Energy (CD refund) | 0.3 s | P3 | `[PREFIJO] single short energy refund zap, one soft positive ping` + Lightning |
| `thunderhorn_death` | `ThunderhornDeathBurst` | 1.4 s | P1 | `[PREFIJO] elite thunder boss defeat, soft big electric pop with a low horn crumble, mini-boss sting` + Lightning |

### 6.11 Voidepup (Shadow — stalker)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `voidepup_bite` | mordisco ×2 | 0.18 s | P1 | `[PREFIJO] single short shadow pup bite, one soft muffled snap, quick` + Shadow |
| `voidepup_dark_venom_apply` | Dark Venom melee | 0.4 s | P1 | `[PREFIJO] single short venom splat, one soft hiss with a low bubble` + Shadow |
| `voidepup_dark_veil_invis` | invisibilidad 0.5 s | 0.5 s | P2 | `[PREFIJO] shadow veil softly fading to invisible, gentle wisp pulled inward` + Shadow |
| `voidepup_dark_veil_reappear` | reaparición tras kill | 0.35 s | P2 | `[PREFIJO] single short reappear from void, one soft reverse wisp` + Shadow |
| `voidepup_sneak_move` | acecho sin línea de visión | 0.35 s | P3 | `[PREFIJO] single short sneaky shadow shuffle, one soft muffled footpad, quiet` + Shadow |
| `voidepup_death` | `VoidepupDeathBurst` | 0.9 s | P1 | `[PREFIJO] dark sphere softly imploding into floating motes, gentle void pop` + Shadow |

### 6.12 Sunward (Light — boss support)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `sunward_beacon_ambient` | presencia pasiva del boss | 4 s loop | P2 | `[PREFIJO] gentle warm golden beacon hum loop, soft radiant pulse, quiet seamless background` + Light |
| `sunward_solar_blessing_cast` | Solar Blessing en aliados | 1.2 s | P1 | `[PREFIJO] soft solar heal wave radiating outward, warm golden wash, supportive` + Light |
| `sunward_solar_blessing_tick` | regeneración aliados 1%/s | 0.25 s | P2 | `[PREFIJO] single short solar regen tick, one soft warm ping, quiet` + Light |
| `sunward_death` | `SunwardDeathBurst` | 1.8 s | P1 | `[PREFIJO] giant sun boss slowly dissolving into a warm radiant bloom, epic yet gentle, golden` + Light |

---

## 7. Skills del jugador (39)

> **Nota:** Las passives "Always on" (Stone Shield, Cooldown Reduction, etc.) no necesitan SFX propios salvo un proc ocasional. Las marcadas con proc sí. Las duraciones entre paréntesis son orientativas para `duration_seconds`.

### 7.1 Fire

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `flameblast` | Flameblast | cast, projectile, impact, burn tick | **Cast (0.35 s):** `[PREFIJO] single short fire cast whoosh, one soft flame gather pop` + Fire · **Projectile (0.4 s):** `[PREFIJO] fast fireball streaking through the air, soft warm whoosh` + Fire · **Impact (0.2 s):** `[PREFIJO] single short fireball splat, one soft sizzle plop` + Fire · **Burn tick (0.2 s):** `[PREFIJO] single short soft fire crackle tick, quiet` + Fire |
| `ignite_burst` | Ignite Burst | charge, explosion, knockback | **Charge (0.8 s):** `[PREFIJO] ignite charge swelling, soft warm building pressure` + Fire · **Explosion (0.6 s):** `[PREFIJO] single short 3-meter AoE fire boom, one soft rounded blast with a gentle ember ring` + Fire · **Knockback (0.3 s):** `[PREFIJO] single short air-push whoosh from the blast center` + Fire |
| `multi_fireball` | Multi Fireball | channel loop, shot repeat, cancel | **Channel (3 s loop):** `[PREFIJO] rapid-fire channel loop, soft repeated small flame pops about every half second, seamless` + Fire · **Cancel (0.4 s):** `[PREFIJO] channel softly fizzling out as the player moves, deflating flame` + Fire |
| `firestorm` | Firestorm | dash whoosh, trail loop, trail ignite | **Dash (0.3 s):** `[PREFIJO] single short fire dash whoosh, one quick warm slip` + Fire · **Trail (2 s loop):** `[PREFIJO] soft burning ground trail crackle loop, gentle seamless` + Fire |
| `volcano` | Volcano | ground rumble, eruption, stun impact | **Rumble (0.8 s):** `[PREFIJO] volcano ground rumble charging underfoot, low soft build` + Fire · **Eruption (0.5 s):** `[PREFIJO] single short volcano geyser pop, one soft warm burst with a stun thud` + Fire |
| `pyroclasm` | Pyroclasm (Ultimate) | sequence charge, eruption ×6 | **Ult charge (2.8 s):** `[PREFIJO] long ultimate pyroclasm charge braam, slow rising epic warm fire build` + Fire · **Eruption each (0.7 s, 2 variantes):** `[PREFIJO] single catastrophic eruption pop, one deep soft warm boom scatter` + Fire |
| `ignite_crit` | Ignite Crit (passive) | crit accent fire | Reutilizar `slime_crit_hit` con capa: `[PREFIJO] single short soft fire critical accent overlay, one quick warm pop` + Fire |

### 7.2 Water

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `healing_wave` | Healing Wave | cast pulse, HoT tick loop | **Cast (1.0 s):** `[PREFIJO] soft healing wave ripple on self, gentle watery wash` + Water · **HoT tick (0.25 s):** `[PREFIJO] single short heal droplet tick, one soft ping, quiet` + Water |
| `tentacles` | Tentacles | channel, grab, DoT tick | **Channel (0.5 s):** `[PREFIJO] water tentacles rising channel, soft gurgle` + Water · **Grab (0.5 s):** `[PREFIJO] tentacles grab pull, soft splash tug` + Water · **DoT tick (0.2 s):** `[PREFIJO] single short wet squeeze tick, quiet` + Water |
| `sea_vortex` | Sea Vortex | spawn, pull loop, center DoT | **Spawn (0.6 s):** `[PREFIJO] large whirlpool opening, soft deep water swirl suck` + Water · **Loop (4 s loop):** `[PREFIJO] whirlpool suction loop, soft bubbling swirl, seamless` + Water |
| `tidal_wave` | Tidal Wave (Ultimate) | charge, wave crash, CC impact | **Charge (2.2 s):** `[PREFIJO] long ultimate tidal wave distant roar building up, slow rising` + Water · **Crash (1.8 s):** `[PREFIJO] massive soft cartoon tidal wave crash sweep, big rounded splash wall` + Water |
| `aquatic_agility` | Aquatic Agility (passive) | move buff ambient | P3 (0.3 s): `[PREFIJO] single short aquatic speed whoosh on sprint start, soft` + Water |

### 7.3 Earth

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `tremor` | Tremor | shockwave, stun ring | **Shockwave (0.5 s):** `[PREFIJO] single short earth shockwave ring, one soft stone ripple` + Earth · **Stun (0.4 s):** `[PREFIJO] single short ground stun bonk, one deep soft thud` + Earth |
| `tectonic_storm` | Tectonic Storm | leap, shockwave chain ×N | **Leap (0.6 s):** `[PREFIJO] earth leap launch rumble, soft low` + Earth · **Chain wave (0.4 s):** `[PREFIJO] single short chained shockwave crack, one soft stone snap` + Earth |
| `stone_shield` | Stone Shield (passive) | shield proc | **Proc (0.3 s):** `[PREFIJO] single short stone shield clunk, one soft rocky barrier` + Earth |
| `tectonic_fortitude` | Tectonic Fortitude (passive) | — | Sin SFX (stat pasivo) |
| `cataclysm` | Cataclysm (Ultimate) | charge, pulse ×3, defense shred | **Charge (2.8 s):** `[PREFIJO] long ultimate cataclysm earth charge, slow deep rising rumble` + Earth · **Pulse (0.6 s ×3):** `[PREFIJO] single earth shatter pulse boom, one soft deep thud` + Earth |
| `volcano` | *(ver Fire)* | | |

### 7.4 Wind

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `wind_dash` | Wind Dash | dash whoosh, arrival | **Dash (0.3 s):** `[PREFIJO] single short wind dash whoosh covering 5 meters, one quick airy zip` + Wind · **Land (0.25 s):** `[PREFIJO] single short soft wind landing puff` + Wind |
| `tornado` | Tornado | spawn, zone loop, pull tick | **Spawn (0.6 s):** `[PREFIJO] tornado funnel spinning up, soft airy build` + Wind · **Loop (4 s loop):** `[PREFIJO] orbiting tornado wind loop, soft spinning gust, seamless` + Wind |
| `hurricane` | Hurricane (Ultimate) | storm charge, map-wide loop, slow debuff | **Charge (2.8 s):** `[PREFIJO] long ultimate hurricane storm summon, slow rising layered wind braam` + Wind · **Loop (8 s loop):** `[PREFIJO] map-wide hurricane wind loop, soft layered gusts, seamless` + Wind |
| `wind_reflexes` | Wind Reflexes (passive) | dodge proc | Reutilizar `slime_dodge` |

### 7.5 Lightning

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `chain_lightning` | Chain Lightning | cast, arc jump ×3, mini-stun | **Cast (0.3 s):** `[PREFIJO] single short chain lightning cast, one soft zap` + Lightning · **Arc (0.5 s):** `[PREFIJO] electric arc hopping between three enemies, soft crackle hops` + Lightning |
| `thunder_charge` | Thunder Charge | charge, dash, AoE blast | **Charge (0.8 s):** `[PREFIJO] thunder charge electric buildup, soft rising hum` + Lightning · **Dash (0.3 s):** `[PREFIJO] single short lightning body dash streak, one quick zip` + Lightning · **Blast (0.5 s):** `[PREFIJO] single short thunder AoE boom zap, one soft rounded blast` + Lightning |
| `electric_flash` | Electric Flash | teleport dash, chain on path | **Teleport (0.2 s):** `[PREFIJO] single short electric teleport flash, one quick zip` + Lightning · **Chain (0.4 s):** `[PREFIJO] lightning chain along the dash path, soft rapid zaps` + Lightning |
| `electric_tempest` | Electric Tempest | storm aura loop, heal tick, shock tick | **Aura loop (3 s loop):** `[PREFIJO] electric tempest aura loop, soft surrounding zap field, seamless` + Lightning · **Heal tick (0.25 s):** `[PREFIJO] single short self-heal spark, one soft ping` + Lightning |
| `conduction` | Conduction (passive) | crit accent lightning | `[PREFIJO] single short soft lightning critical accent overlay, one quick zap` + Lightning |

### 7.6 Shadow

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `dark_venom` | Dark Venom | apply, DoT tick ×5s | **Apply (0.4 s):** `[PREFIJO] single short dark venom splat bite, one soft hiss` + Shadow · **DoT tick (0.2 s):** `[PREFIJO] single short poison bubble tick, quiet` + Shadow |
| `toxic_embrace` | Toxic Embrace | zone spawn, pull, poison burst | **Spawn (0.6 s):** `[PREFIJO] toxic shadow zone opening, soft misty hiss` + Shadow · **Pull (0.5 s):** `[PREFIJO] soft AoE shadow pull suction` + Shadow · **Poison (0.5 s):** `[PREFIJO] single short poison cloud pop on trapped enemies, one soft burst` + Shadow |
| `dark_veil` | Dark Veil (passive) | invis proc on kill | Reutilizar `voidepup_dark_veil_invis` / `reappear` |
| `spectral_armor` | Spectral Armor (passive) | phase flicker every 1s | **Phase (0.15 s):** `[PREFIJO] single short spectral phase flicker, one soft ghostly shimmer, quiet` + Shadow |

### 7.7 Light

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `solar_blessing` | Solar Blessing (passive) | regen tick | Reutilizar `sunward_solar_blessing_tick` |
| `radiant_heal` | Radiant Heal | big heal burst, regen buff | **Burst (0.8 s):** `[PREFIJO] soft large radiant heal burst, gentle warm golden wash` + Light · **Buff (2 s loop):** `[PREFIJO] soft ongoing regen halo hum loop, gentle warm, seamless` + Light |
| `radiant_aura` | Radiant Aura (passive) | aura hum on marked enemies | **Aura (2 s loop):** `[PREFIJO] soft radiant debuff aura hum on enemy, gentle warm buzz, seamless` + Light |

### 7.8 Neutral / híbridos

| Skill ID | Nombre | SFX necesarios | Prompts |
|----------|--------|----------------|---------|
| `bloodthirst` | Bloodthirst (passive) | lifesteal heal tick | **Lifesteal (0.25 s):** `[PREFIJO] single short life-steal heal tick, one soft warm absorb, quiet` |
| `essence_magnet` | Essence Magnet (passive) | magnet pull on loot | **Magnet (0.4 s):** `[PREFIJO] soft loot magnet pull whoosh, items drawn inward` |
| `elemental_mastery` | Elemental Mastery (passive) | weakness hit accent | Reutilizar `creature_hit_super_effective` |
| `cooldown_reduction` | Cooldown Reduction (passive) | — | Sin SFX |
| `surplus_energy` | Surplus Energy (passive) | CD refund proc | Reutilizar `thunderhorn_surplus_energy` |
| `firestorm` | *(ver Fire)* | | |
| `apocalypse` | Apocalypse (Ultimate) | combo sequence fire+water+earth | **Charge (3.2 s):** `[PREFIJO] long ultimate apocalypse tri-element charge, slow epic rising braam` · **Fire hit (0.4 s):** `[PREFIJO] single soft elemental boom` + Fire · **Water hit (0.4 s):** `[PREFIJO] single soft elemental boom` + Water · **Earth hit (0.4 s):** `[PREFIJO] single soft elemental boom` + Earth · **Finale (2.2 s):** `[PREFIJO] big apocalypse tri-element finale detonation, soft layered cartoon cataclysm, rounded low end` |

---

## 8. Estados de combate (cross-cutting)

| ID | Trigger | Duración | P | Prompt |
|----|---------|----------|---|--------|
| `dot_burn_tick` | `BurnDotView` / `DotStatusLogic` | 0.2 s | P1 | `[PREFIJO] single short soft fire DoT crackle tick, quiet` + Fire |
| `dot_venom_tick` | `DarkVenomDotView` | 0.2 s | P1 | `[PREFIJO] single short soft poison DoT bubble tick, quiet` + Shadow |
| `dot_tentacles_tick` | `TentaclesDotView` | 0.2 s | P1 | `[PREFIJO] single short soft wet squeeze tick, quiet` + Water |
| `heal_generic` | `IHealable.Heal` | 0.25 s | P1 | `[PREFIJO] single short soft heal ping, one warm gentle blip` + Light |
| `knockback_impact` | knockback landing | 0.25 s | P2 | `[PREFIJO] single short soft body landing thud after knockback` |
| `pull_suction` | pull continuo | 0.4 s | P2 | `[PREFIJO] soft continuous magical pull suction whoosh` |
| `stun_impact` | stun apply | 0.4 s | P1 | `[PREFIJO] single short soft stun bonk with gentle stars` |
| `skill_cast_generic` | `SkillExecutor.Cast` fallback | 0.35 s | P0 | `[PREFIJO] single short generic skill cast whoosh, one soft magical release` |
| `skill_impact_generic` | `SkillImpactVfx` | 0.2 s | P0 | `[PREFIJO] single short generic skill hit, one soft element-neutral pop, quick decay` |
| `skill_impact_fire` | SkillImpactVfx fire | 0.2 s | P1 | `[PREFIJO] single short generic skill hit, one soft pop` + Fire |
| `skill_impact_water` | SkillImpactVfx water | 0.2 s | P1 | `[PREFIJO] single short generic skill hit, one soft pop` + Water |
| `skill_impact_earth` | SkillImpactVfx earth | 0.2 s | P1 | `[PREFIJO] single short generic skill hit, one soft pop` + Earth |
| `skill_impact_wind` | SkillImpactVfx wind | 0.2 s | P1 | `[PREFIJO] single short generic skill hit, one soft pop` + Wind |
| `skill_impact_lightning` | SkillImpactVfx lightning | 0.2 s | P1 | `[PREFIJO] single short generic skill hit, one soft pop` + Lightning |
| `skill_impact_shadow` | SkillImpactVfx shadow | 0.2 s | P1 | `[PREFIJO] single short generic skill hit, one soft pop` + Shadow |
| `skill_impact_light` | SkillImpactVfx light | 0.2 s | P1 | `[PREFIJO] single short generic skill hit, one soft pop` + Light |

---

## 9. Loot, economía y progresión en run

> Estos sonidos suelen reproducirse **aislados**, así que aquí sí se permite algo de brillo en las recompensas (pickup, fanfarrias). Aun así, los pickups son one-shots cortos.

| ID | Trigger (código) | Duración | P | Prompt |
|----|------------------|----------|---|--------|
| `loot_orb_spawn` | `LootDropper.DropForDefinition` | 0.3 s | P0 | `[PREFIJO] single short loot orb pop-out from defeated enemy, one soft item-appear blip` |
| `loot_magnet_pull` | `LootPickup` — dentro de attract range | 0.5 s loop | P1 | `[PREFIJO] soft loot magnet pull whoosh toward player, gentle short seamless loop, quiet` |
| `loot_pickup_gold` | `LootCollectedEvent` Gold | 0.25 s | P0 | `[PREFIJO] single short gold coin pickup, one warm coin clink, satisfying and smooth (plays alone)` |
| `loot_pickup_gem` | Gem | 0.3 s | P1 | `[PREFIJO] single short gem pickup, one soft mellow crystal ping` |
| `loot_pickup_fusionite` | Fusionite | 0.3 s | P1 | `[PREFIJO] single short fusionite pickup, one soft fusion energy blip` |
| `loot_pickup_essence` | Essence | 0.25 s | P1 | `[PREFIJO] single short essence absorb into slime, one soft warm suck` |
| `loot_pickup_pure_skill` | `PureSkillCollectedEvent` | 0.6 s | P0 | `[PREFIJO] short rare pure-skill orb pickup fanfare, warm reveal chime, lightly epic and smooth (plays alone)` |
| `loot_near_miss` | `NearMissEvent` | 0.4 s | P2 | `[PREFIJO] single short near-miss wah-wah blip, soft cute disappointment, gentle` |
| `fusion_complete` | `FusionCompletedEvent` + `FusionSuccessVfx` | 1.2 s | P1 | `[PREFIJO] fusion success burst, warm merging swell, a new skill is born, rounded (plays alone)` |
| `skill_granted` | `SkillGrantedEvent` | 0.5 s | P2 | `[PREFIJO] short new-skill acquired sting, warm positive unlock` |
| `skill_tier_up` | `SkillTierUpgradedEvent` | 0.6 s | P2 | `[PREFIJO] short skill tier upgrade sting, gentle ascending swell` |
| `skill_recycled` | `SkillRecycledEvent` | 0.4 s | P3 | `[PREFIJO] single short skill recycle dissolve, one soft whoosh into essence` |
| `wall_hit` | `DPSWall.TakeDamage` + `WallHitFeedback` | 0.2 s | P0 | `[PREFIJO] single short DPS wall hit, one soft stone chip thud, rhythmic, low` |
| `wall_hit_weak` | hit con debilidad elemental 2× | 0.25 s | P1 | `[PREFIJO] single short super-effective wall hit, one warm crack, slightly brighter but smooth` |
| `wall_break` | `WallBrokenEvent` + `OnWallBrokenVisual` | 1.5 s | P0 | `[PREFIJO] DPS wall shattering breakthrough, satisfying rounded stone collapse, triumphant (plays alone)` |
| `wall_break_gold_rain` | gold grant al romper muro | 0.8 s | P2 | `[PREFIJO] soft coin shower after wall break, gentle cascading clinks` |
| `zone_enter` | `Zone.OnTriggerEnter` / `Zone.Activate` | 1.0 s | P1 | `[PREFIJO] biome zone-enter transition whoosh, soft discovery sting` |
| `zone_clear` | `ZoneClearedEvent` | 1.5 s | P0 | `[PREFIJO] zone cleared victory fanfare, short warm cozy celebration (plays alone)` |
| `run_start` | `RunStartedEvent` / `RunSessionManager` | 0.8 s | P1 | `[PREFIJO] run-start adventure sting, upbeat warm expedition begin` |
| `run_end_victory` | `RunEndedEvent` — win | 1.5 s | P1 | `[PREFIJO] run complete victory fanfare, warm triumphant and cozy (plays alone)` |
| `run_end_defeat` | `PlayerDiedEvent` | 1.0 s | P1 | `[PREFIJO] gentle run-defeat sting, soft mellow descending tone` |
| `player_death` | (mismo evento, capa adicional) | — | P0 | Reutilizar `slime_death` + `run_end_defeat` |

---

## 10. Ambientes de bioma (loops — NO música)

Generados con `BiomeAmbientVfxDirector` — ráfagas cada 4–16 s. Necesitas **loop base** + **one-shots de ráfaga**.

> **Producción:** loops base con `prompt_influence` bajo (0.30–0.45) y volumen bajo para que no compitan con el combate; los bursts son one-shots suaves.

| ID | Bioma | Duración | P | Prompt |
|----|-------|----------|---|--------|
| `ambient_forest_loop` | Forest (índice 0) | 15 s loop | P1 | `[PREFIJO] cozy forest ambient loop, gentle rustling leaves and soft distant birds, light wind, warm and calm, low volume, seamless loop` |
| `ambient_forest_burst_wind` | Forest burst | 2 s | P2 | `[PREFIJO] single soft forest wind gust through leaves, gentle whoosh rustle` |
| `ambient_forest_burst_dust` | Forest burst | 1.5 s | P3 | `[PREFIJO] single soft light pollen dust puff in a sunny forest, quiet` |
| `ambient_desert_loop` | Desert (índice 1) | 15 s loop | P1 | `[PREFIJO] cozy cartoon desert ambient loop, warm dry breeze, soft distant sand hiss, calm and open, low volume, seamless loop` |
| `ambient_desert_burst_gust` | Desert burst | 2 s | P2 | `[PREFIJO] single soft sand gust whoosh across the desert floor, gentle dust swirl` |
| `ambient_desert_burst_haze` | Desert burst | 2 s | P3 | `[PREFIJO] single soft heat-shimmer wavering tone, subtle airy wobble, quiet` |
| `ambient_snow_loop` | Snow (índice 2) | 15 s loop | P1 | `[PREFIJO] cozy snow biome ambient loop, soft wind and gentle distant falling snow, calm cold, low volume, seamless loop` |
| `ambient_snow_burst_wind` | Snow burst | 2 s | P2 | `[PREFIJO] single soft cold wind gust over a snow field, gentle crisp whoosh` |
| `ambient_snow_burst_flurry` | Snow burst | 1.5 s | P3 | `[PREFIJO] single soft snow flurry sprinkle passing overhead, quiet` |

---

## 11. Rareza de loot (capas opcionales sobre spawn/pickup)

| Rarity | Color | SFX extra al spawn |
|--------|-------|-------------------|
| Common | `#B0B8D0` | Base `loot_orb_spawn` |
| Uncommon | `#76E39B` | `[PREFIJO] single short uncommon loot soft pulse on spawn` |
| Rare | `#7AA2FF` | `[PREFIJO] single short rare loot soft particle whoosh on spawn` |
| Epic | `#C79BFF` | `[PREFIJO] single short epic loot soft ground ring on spawn` |
| Legendary | `#FFCF5A` | `[PREFIJO] short legendary loot warm chime swell on spawn, big but smooth (plays alone)` |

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

> **Mezcla en Unity (recomendado dado el problema de superposición):** enruta los SFX de combate repetidos (hits, disparos, ticks) por un `AudioMixerGroup` con un **limiter/compresor suave** y un ligero *low-pass* (~12–14 kHz) para domar agudos; aplica *voice limiting* (máx. N instancias por clip) y pequeñas variaciones de pitch (±5–8 %) por reproducción para evitar fatiga por repetición.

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

Formato: **WAV mono** para SFX cortos (ahorra memoria en mobile). Estéreo solo para ultimates/ambientes. El WAV de ElevenLabs sale a **48 kHz**; al importar a Unity deja que el importador lo recodifique (Vorbis/ADPCM) y fuerza mono en los SFX cortos.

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
4. **Mix mobile** — transientes suaves y volumen contenido en los SFX repetidos; pedir `smooth rounded low end`, evitar `deep cinematic sub-bass` y brillo en agudos. Domar en el mixer (ver §12).
5. **A/B en ElevenLabs** — el motor genera varias variantes por prompt; para ahorrar créditos, fija `duration_seconds` y genera primero 1 candidato; solo pide 2–3 extra en los P0/P1 clave.
6. **Estado actual del proyecto** — F15 Audio System está **pending** en `slime_evolve_master_guide.html`; no hay `SoundManager` ni clips en `_Project`.

---

*Generado a partir de auditoría de `Assets/_Project/`, `skills.csv`, `creatures.csv`, `GAME_CONTEXT.md`, `ART_BIBLE.md`, la documentación oficial de ElevenLabs Sound Effects (prompting guide + API reference) y feedback de generación real.*
