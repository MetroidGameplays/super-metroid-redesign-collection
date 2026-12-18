# Super Metroid Redesign — Collection (SMR_Collection)

Coleção de patches **IPS** para aplicar sobre a **Super Metroid Redesign: Axeil Edition FINAL** pura (sem header, CRC32 `D96D0213`).

> **Aviso:** este repositório **não** distribui ROMs comerciais nem a ROM base da Axeil Edition. Apenas os patches IPS e documentação.

## Edições incluídas (`v0.1.3`)

| Edição | Arquivo IPS | Tamanho / CRC32 (IPS) | CRC32 (ROM resultante) |
|---|---|---:|---|
| **Vanilla Edition** | `Vanilla` | 35.293 B / `AC4C7D15` | `8A3D0F29` |
| **Project Base Edition** | `Project Base` | 36.370 B / `7E7E33F1` | `855F7DC6` |
| **Definitive Edition (EN)** | `Definitive EN` | 48.378 B / `A6F2A978` | `54EB2039` |
| **Definitive Edition (PT-BR)** | `Definitive PT-BR` | 48.378 B / `68E44718` | `A11298A1` |

**SHA-256 do pacote `SMR_Collection_v0.1.3.zip`:**

## Como aplicar

1. Obtenha sua própria cópia limpa da **Axeil Edition FINAL** (sem header, CRC32 `D96D0213`).
2. Baixe `SMR_Collection_v0.1.3.zip` na aba **Releases**.
3. Aplique o IPS da edição desejada com o **Lunar IPS** ou **Floating IPS (Flips)**.
4. Confira o CRC32 da ROM gerada na tabela acima.

## O que mudou na `v0.1.3`

- **Física e movimentação:** restauração da conservação de movimento horizontal da Axeil (`$91:800E`) e dos raios verticais de 6 poses (`$15/$16`, `$29/$2A`, `$83/$84`).
- **Spring Ball & Giro:** impulso da Spring Ball separado do Hi-Jump (`4,875` em Vanilla/Project Base; `6,75` no preset AXEIL), correção da animação em `$90:831E` e port do giro da Project Base (`$19/$1A`).
- **Estátua de Brinstar por preset:** na Definitive (EN e PT-BR), o pickup vira **Missile (`$EEDB`, +2)** no preset **VANILLA** e mantém a **Dash Ball (`$EEF3`)** em **P.BASE** e **AXEIL**. Na Vanilla fixa também é Missile; na Project Base fixa é Dash Ball.
- **Morph Ball (P.BASE / Project Base):** correção da paleta via chamada a `$85:FD00` (antes saía cinza/desbotada).
- **Qualidade de vida & visual:**
  - `FASTER SAVE OFF` restaurado aos **168 quadros** originais (com pergunta e aviso de save) nos 3 presets da Definitive.
  - **Som original da Bomb** restaurado na Project Base e nos 3 presets da Definitive.
  - Remoção dos **3 quadrados verdes** residuais no HUD.
  - `FASTER_CERES=0` e Moon Walk desligado por padrão no preset/edição Vanilla.

## Validação e limites conhecidos

- Suíte automatizada oficial: **110/110 aprovados** (build determinístico e compatível com `SRAM v9`).
- **Ainda pendente:** teste em hardware real, campanha completa e conferência auditiva manual do som da Bomb. Algumas animações residuais de Spring Ball/Crumble no preset AXEIL vs. Axeil FINAL ficam para revisões futuras.
