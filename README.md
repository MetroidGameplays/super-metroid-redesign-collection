# Super Metroid Redesign — Collection (`SMR_Collection`)

**Idioma / Language:** [Português (BR)](#-português-br) | [English](#-english)

---

## 🇧🇷 Português (BR)

Coleção de patches **IPS** para aplicar sobre a **Super Metroid Redesign: Axeil Edition FINAL** pura (sem header, CRC32 `D96D0213`).

> **Aviso:** este repositório **não** distribui ROMs comerciais nem a ROM base da Axeil Edition. Apenas os patches IPS e documentação.

### O que é cada edição?

* **Vanilla Edition:** focada na experiência mais clássica. Mantém a sequência padrão da Ceres (`FASTER_CERES=0`), Moon Walk desligado por padrão, Wall Jump liberado desde o início e substitui o pickup da estátua Chozo de Brinstar por um **Missile Pack** (`$EEDB`, +2 mísseis).
* **Project Base Edition:** traz a jogabilidade inspirada na Project Base. Inclui a **Dash Ball** na estátua Chozo de Brinstar (`$EEF3`), port do giro da Project Base (`$19/$1A`), paleta da Morph Ball corrigida e som original da Bomb restaurado.
* **Definitive Edition (EN e PT-BR):** reúne os presets **VANILLA**, **P.BASE** e **AXEIL** em uma única ROM (disponível em inglês ou português do Brasil), com menu de opções. O item da estátua Chozo de Brinstar é definido pelo **preset** (**Missile Pack** no `VANILLA`; **Dash Ball** em `P.BASE` e `AXEIL`), inclui `FASTER SAVE OFF` restaurado aos 168 quadros originais e é compatível com `SRAM v9`.

### Edições e hashes (`v0.1.3`)

| Edição | Tamanho (IPS) | CRC32 (IPS) | CRC32 (ROM resultante) |
|---|---:|---|---|
| **Vanilla Edition** | 35.293 B | `AC4C7D15` | `8A3D0F29` |
| **Project Base Edition** | 36.370 B | `7E7E33F1` | `855F7DC6` |
| **Definitive Edition (EN)** | 48.378 B | `A6F2A978` | `54EB2039` |
| **Definitive Edition (PT-BR)** | 48.378 B | `68E44718` | `A11298A1` |

**SHA-256 do pacote `SMR_Collection_v0.1.3.zip`:**
```text
d6d16108…db7ff
```
*(Substitua acima pelo hash completo gerado em `work/SMR_QA/PRONTO_PARA_FLAVIO.md`.)*

### Como obter a ROM base e aplicar

1. A base se monta aplicando `REDESIGN_AXEIL_EDITION_FINAL.ips` sobre a sua própria cópia limpa da ROM **JU** (sem header, CRC32 `D63ED5F8`).
2. Confira se a ROM resultante (**Axeil Edition FINAL** pura) tem CRC32 **`D96D0213`**. **Aplicar os patches desta coleção direto na ROM JU gera uma ROM inválida.**
3. Baixe `SMR_Collection_v0.1.3.zip` na aba [Releases](https://github.com/MetroidGameplays/super-metroid-redesign-collection/releases/tag/v0.1.3).
4. Aplique o IPS da edição desejada com o **Lunar IPS** ou **Floating IPS (Flips)**.
5. Confira o CRC32 da ROM gerada na tabela acima.

### O que mudou na `v0.1.3`

* **Física e movimentação:** restauração da conservação de movimento horizontal da Axeil (`$91:800E`) e dos raios verticais de 6 poses (`$15/$16`, `$29/$2A`, `$83/$84`).
* **Spring Ball e giro:** a altura do salto da Spring Ball não depende mais do bit da Spring Ball; o pickup continua dando Hi-Jump e Spring Ball juntos (`4,875` em Vanilla/Project Base; `6,75` no preset `AXEIL`). Animação corrigida em `$90:831E` e port do giro da Project Base (`$19/$1A`).
* **Estátua Chozo de Brinstar:** na Definitive (EN e PT-BR), o item é definido pelo preset — **Missile Pack (`$EEDB`, +2)** no **VANILLA** e **Dash Ball (`$EEF3`)** em **P.BASE** e **AXEIL**. Na Vanilla fixa também é Missile Pack; na Project Base fixa é Dash Ball. *(A opção `DASH BALL` do menu só liga/desliga a habilidade.)*
* **Morph Ball (P.BASE / Project Base):** correção da paleta via chamada a `$85:FD00` (antes saía cinza/desbotada).
* **Qualidade de vida e visual:** `FASTER SAVE OFF` restaurado aos **168 quadros** originais nos 3 presets da Definitive, **som original da Bomb** restaurado, remoção dos **3 quadrados verdes** residuais no HUD, e `FASTER_CERES=0` / Moon Walk desligado por padrão na edição/preset Vanilla.

### Validação e limites conhecidos

* Suíte automatizada oficial: **110/110 aprovados** (build determinístico e compatível com `SRAM v9`).
* **Pendente:** teste em hardware real, campanha completa e conferência auditiva manual do som da Bomb.

---

## 🇺🇸 English

A collection of **IPS** patches designed to be applied over a clean, headerless **Super Metroid Redesign: Axeil Edition FINAL** ROM (CRC32 `D96D0213`).

> **Disclaimer:** this repository does **not** distribute commercial ROMs or the base Axeil Edition ROM — only IPS patches and documentation.

### What is each edition?

* **Vanilla Edition:** focused on a classic experience. Keeps the standard Ceres sequence (`FASTER_CERES=0`), Moon Walk off by default, Wall Jump available from the start, and replaces the Brinstar Chozo statue pickup with a **Missile Pack** (`$EEDB`, +2 missiles).
* **Project Base Edition:** brings Project Base-inspired gameplay. Features the **Dash Ball** at the Brinstar Chozo statue (`$EEF3`), ported Project Base spin (`$19/$1A`), fixed Morph Ball palette, and restored original Bomb sound.
* **Definitive Edition (EN & PT-BR):** combines the **VANILLA**, **P.BASE**, and **AXEIL** presets in a single ROM (available in English or Brazilian Portuguese) with an options menu. The Brinstar Chozo statue item is determined by the **preset** (**Missile Pack** on `VANILLA`; **Dash Ball** on `P.BASE` and `AXEIL`), restores `FASTER SAVE OFF` (168 frames), and keeps `SRAM v9` compatibility.

### Editions & hashes (`v0.1.3`)

| Edition | IPS Size | IPS CRC32 | Output ROM CRC32 |
|---|---:|---|---|
| **Vanilla Edition** | 35,293 B | `AC4C7D15` | `8A3D0F29` |
| **Project Base Edition** | 36,370 B | `7E7E33F1` | `855F7DC6` |
| **Definitive Edition (EN)** | 48,378 B | `A6F2A978` | `54EB2039` |
| **Definitive Edition (PT-BR)** | 48,378 B | `68E44718` | `A11298A1` |

**`SMR_Collection_v0.1.3.zip` SHA-256:**
```text
d6d16108…db7ff
```
*(Replace with the full hash from `work/SMR_QA/PRONTO_PARA_FLAVIO.md`.)*

### How to get the base ROM and apply

1. Build the base ROM by applying `REDESIGN_AXEIL_EDITION_FINAL.ips` over your own clean, headerless **JU** ROM (CRC32 `D63ED5F8`).
2. Verify that the resulting **Axeil Edition FINAL** ROM has CRC32 **`D96D0213`**. **Applying these patches directly to the JU ROM produces an invalid ROM.**
3. Download `SMR_Collection_v0.1.3.zip` from [Releases](https://github.com/MetroidGameplays/super-metroid-redesign-collection/releases/tag/v0.1.3).
4. Apply the IPS patch for your chosen edition using **Lunar IPS** or **Floating IPS (Flips)**.
5. Verify the output ROM's CRC32 against the table above.

### Changelog (`v0.1.3`)

* **Physics & movement:** restored Axeil horizontal momentum conservation (`$91:800E`) and 6-pose vertical beams (`$15/$16`, `$29/$2A`, `$83/$84`).
* **Spring Ball & spin:** Spring Ball jump height no longer depends on the Spring Ball bit; the pickup still grants both Hi-Jump and Spring Ball together (`4.875` on Vanilla/Project Base; `6.75` on the `AXEIL` preset). Fixed the animation at `$90:831E` and ported the Project Base spin (`$19/$1A`).
* **Brinstar Chozo statue:** in Definitive (EN & PT-BR), the item is set by the preset — **Missile Pack (`$EEDB`, +2)** on **VANILLA** and **Dash Ball (`$EEF3`)** on **P.BASE** and **AXEIL**. Vanilla standalone also gives a Missile Pack; Project Base standalone gives Dash Ball. *(The `DASH BALL` menu toggle only enables/disables the ability.)*
* **Morph Ball (P.BASE / Project Base):** fixed the palette via a call to `$85:FD00` (previously faded/gray).
* **QoL & visuals:** restored `FASTER SAVE OFF` (168 frames) across all 3 Definitive presets, restored the original **Bomb sound**, removed 3 leftover green squares from the HUD, and set `FASTER_CERES=0` / Moon Walk off by default on Vanilla.

### Validation & known limits

* Official automated test suite: **110/110 passing** (deterministic build, `SRAM v9` compatible).
* **Still pending:** real hardware testing, full playthrough, and manual audio check of the Bomb explosion.
