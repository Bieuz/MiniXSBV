# Vodka vs MiniXS rc.7 — comparação e candidatos de port

- **Data:** 2026-12-13
- **MiniXS:** `v2.2.0-rc.7` (`a6fd98e`), branch `work/rc7-improvements`
- **Vodka:** [skuza-oss/vodka](https://github.com/skuza-oss/vodka), HEAD `18918459d5c196a6a7704b281de2ac7b06334567`
- **Escopo:** comparação de arquitetura e propostas de port. Números do Vodka são claims do README/CHANGELOG deles, não reproduzidos aqui; o número que vale é o A/B local.

## Veredito

A vantagem do Vodka não é uma flag mágica: são **três mudanças arquiteturais ligadas por padrão** (async compute real, gravação diferida de listas, envio fatiado) + **build com Fat LTO/PGO** + bastante trabalho de shader/RT/VRAM. Várias ideias do upstream que estavam na nossa lista **já estão no MiniXS** (algumas com caminho AMD próprio), então não vale re-portar. O que sobrou de “fácil e implementável” é pouco, mas tem uma sequência clara de ROI.

## O que já está coberto (não é proposta)

| Ideia | Onde já está no MiniXS |
|---|---|
| Dedup/coalescing de texturas SHADER_READ (#4241) | `draw.rs` — `TexReadCache`, com caminho imediato na AMD |
| Coalescer listas GRAPHICS antes do submit (#2581) | `foldsends.rs` — `LARP_FOLD_SENDS` default ON |
| W32 barrier opt (#772) | já implementado |
| COPY enhanced barrier com guarda AMD (#2593) | `LARP_COPY_ENHANCED_BARRIER` |
| Dependent-culling guard (#6576) | `LARP_CULL_FIRST` |
| Classifier UINT nos 3 hashes | `larp-shader/src/emit/by_hash.rs:376` — incondicional (Vodka gateia por AMD) |
| `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES` | `larp-shader/src/emit/rayquery.rs:128,226` — já aplicado |
| Dedup/subsumption de global barriers | `barriers.rs:1034` `dedup_kept` já remove duplicatas e subsumidos |
| Release held / view mirror / reaper | `perf_flags.rs` + `renderopt.rs` equivalentes |
| Empty-TLAS AMD / dispatch sem host pronto | `rt.rs:338-347` e `rt.rs:1649-1668` |

Ou seja: **barrier merge não é gap** — o MiniXS já tem a parte de dedup/subsumption. Só faltam duas extensões pequenas (union de access com mesmo sync e expansão de sync agregado), impacto provavelmente baixo.

## Frente A — backlog do nosso repo

Itens que já estavam separados (PRs upstream abertos + TODOs internos), com status real:

| # | Item | Onde | Esforço | Status/observação |
|---|---|---|---|---|
| A1 | **Fat LTO + `codegen-units=1`** (e opcional PGO) | `Cargo.toml:93-97`, `.github/workflows/release.yml:66` | S | Hoje é `lto="thin"`, sem CGU=1, sem `target-cpu`. É a proposta mais barata |
| A2 | **#2253** — subir uploads da copy queue antes de `texture_send` | `host.rs:11090` vs `11122-11137` | S | Hoje: texturas → small/heap → `signal_copies`. Upstream mediu espera “atrás da copy queue” 2.93→0.64 ms na 4080; na AMD precisa A/B. **Spike feito neste branch**: opt-in `LARP_UPLOADS_AHEAD=1` (default OFF), A/B de paridade em AMD Windows (RDNA4) |
| A3 | **#6555** — leitura AVX2 no `mips::tight` | `mips.rs:2889` | S | Hoje é cópia escalar por linha; precisa MFENCE e tratamento de cauda/alinhamento |
| A4 | **#2694** — pré-criar texturas de mip-drop/upgrade fora da submit thread | upload de mips | M | Opt-in; histórico +1.5 FPS na 3080. Não existe `LARP_PRECREATE_MIPS` |
| A5 | **#5400** — cópias mirrored ≤1 MiB em heaps SHARED do ownedslab | `shadow.rs:5208`, `ownedslab.rs:245` | M | Hoje `mirrored()` usa `shared_buffer(Pool::Copies)` + `card_for(size)` committed individual; o ownedslab só tem pool DEFAULT. Relevante em WDDM/AMD |
| A6 | **#6564** — recuperação de falha de `Close()` | listas | M | Estabilidade, não FPS |
| A7 | **#6543** — rota de benchmark repetível no centro | ferramenta | L | ~1600 linhas; valor metodológico alto, mas não é “fácil” |
| A8 | **#6566** — mip bias adaptativo | sampler | M | Opt-in, tradeoff qualidade/perf; 3 arquivos |
| A9 | **#5971** — FP16 nativo SM6.2 | shader | L | Off por padrão, sem claim de runtime; não recomendo agora |
| A10 | **#6020** — escolher adapter por LUID | `adapter.rs` | M | Só relevante multi-GPU; você tem uma GPU |
| A11 | **#4119** — filas de aposentadoria append-sort | allocators | L | ~1900 linhas; baixo ROI imediato |
| A12 | **#6560** — `LARP_SCOPED_COPY_BARRIER` | 7 arquivos | S | Já portado e testado; A/B deu paridade; default OFF |

Item interno que virou módulo no Vodka: **GPU detile** (`mips.rs:56` já diz que detilar na placa economiza a segunda passada da CPU). Está na Frente B porque o Vodka tem a implementação pronta.

## Frente B — o que é fácil/implementável do Vodka

### S — horas a poucos dias

| # | Item | Arquivo no Vodka | O que portar | Risco/impacto |
|---|---|---|---|---|
| B1 | **Build profile** | `Cargo.toml` (`lto="fat"`), script de release (`RUSTFLAGS=-C target-cpu=x86-64-v3`), PGO | Fat LTO + `codegen-units=1`; PGO depois | Risco baixo; build fica bem mais lento. Claim Vodka: +4.10 FPS mediana e −0.50 ms prep **sobre thin LTO** (inclui PGO). `x86-64-v3` exige AVX2 — para o seu PC pode, mas para distribuição ampla eu deixaria fora do build oficial ou atrás de build separado |
| B2 | **#2253 ordering** | `host/sendprep.rs` equivalente + `host.rs` | Mover `small_and_heap_send`/`small_send`/`heapfeed::send` para antes de `texture_send` | Baixo; ganho de latência de upload, não de FPS puro. A/B obrigatório na AMD. **Spike feito neste branch**: opt-in `LARP_UPLOADS_AHEAD=1` (default OFF), com A/B de paridade em AMD Windows (RDNA4) |
| B3 | **AVX2 `tight`** | `#6555` upstream (Vodka tem cópia equivalente) | `mips.rs:2889` | Baixo; ganho de CPU prep em streaming/carregamento |
| B4 | **RT `PREFER_FAST_TRACE` só no TLAS** | `rt.rs` linhas ~3005-3036 | Adicionar `PREFER_FAST_TRACE` ao top-level, não ao BLAS | Baixo/médio; só importa com HW RT ligado. MiniXS hoje nem seta essa flag |
| B5 | **Barrier merge (extensão)** | `barriers.rs:870-1010` | `expand_sync` + `merge_access` + union com mesmo sync; split barriers ficam de fora | Baixo; MiniXS já tem dedup/subsumption, então o ganho extra deve ser pequeno. Bom para A/B, não para headline |
| B6 | **Retirement diferido** | `host/sweepfree.rs` (86 linhas) | `LARP_SWEEP`/`LARP_BURY_LAG` para evitar hitches de settle | Baixo/médio; reduz engasgo, não FPS médio |
| B7 | **Mip bias opt-in** | `mip_bias.rs` (381 linhas) | `LARP_MIP_BIAS=auto/auto-soft/<float>` | Baixo risco técnico, mas é tradeoff visual; não é ganho “de graça” |

### M — semanas

| # | Item | Arquivo no Vodka | Observação |
|---|---|---|---|
| B8 | **Caches do texheap** | `texheap.rs` + `d3d12ma/shim.cpp` | `INFO_CACHE`, `NARROW_SEARCH`, block sizes adaptativos e flags no `larp_d3d12ma_create`. O shim do MiniXS hoje não recebe flags. Ataca custo de alocação/hitch, não FPS de render |
| B9 | **Ownedslab SHARED** | `ownedslab.rs` + `shadow.rs` | Mesmo #5400; pool SHARED para mirrored pequenos. Relevante no seu AMD/WDDM |
| B10 | **Upload arenas** | `perf_flags.rs` (`UPLOAD_ARENA_SHARED`, `UPLOAD_ARENA_AHEAD`, `HEAP_GROW_ONE`, `ASYNC_RESIDENT`, `UPLOAD_HEAP_RETAIN`) | MiniXS tem arena em `texevents.rs`, mas não os modos compartilhado/background. Ataca prep e streaming; precisa adaptar ao desenho de `heaps.rs`/`texevents.rs` |
| B11 | **#2694 precreate mips** | upstream | Idem A4 |
| B12 | **GPU detile** | `detile_gpu.rs` (742 linhas) | `LARP_GPU_DETILE` default ON no Vodka. Elimina a segunda passada da CPU; bom para load/streaming. Esforço médio-alto |
| B13 | **PostFX strips** | `larp-shader/src/emit/postfx.rs` (993 linhas) | Toggles de vinheta, bordas escuras, DoF, heat haze. Heat haze economiza 6–8 samples de textura por pixel. **Muda visual**; é opção de usuário, não otimização pura |

### L — arquitetural

| # | Item | Arquivo no Vodka | Por que é grande |
|---|---|---|---|
| B14 | **Async compute real** | `queues.rs`, `allocators.rs`, preludes de lista | MiniXS: `queues.rs:82` fixava `COMPUTE_TYPE = DIRECT`; `allocators.rs` só tinha DIRECT/COPY. Precisa de listas e preludes compute-typed, sem transições de estágio gráfico, allocator COMPUTE e revisão de todos os sends/copy-backs. Claim Vodka: +14.2% city 1% lows. **Maior potencial e maior risco**; na AMD o ganho pode ser menor porque já existe uma segunda fila DIRECT fazendo overlap. **Spike feito neste branch**: opt-in `LARP_ASYNC_COMPUTE=1` (default OFF), com A/B de paridade em AMD Windows (RDNA4) |
| B15 | **Listas diferidas/thin** | `list/thin.rs` (2613 linhas) | Grava argumentos num stream e traduz em worker threads. Claim Vodka: +6.8% city FPS. Port grande, mexe no coração da gravação |
| B16 | **Sendprep fatiado** | `host/sendprep.rs` (756 linhas) | Divide submits pesados em até 3 grupos em fronteiras de dependência. Claim: até 1.29 ms/frame e +4–7 FPS de 1% low. Grande, mas menos invasivo que thin lists |

## Sequência recomendada

1. **B1 — build profile.** É o único que não mexe em lógica de runtime e dá para medir com dois exes no mesmo launcher. Faça `lto="fat"` + `codegen-units=1` primeiro; `target-cpu=x86-64-v3` e PGO em A/B separado.
2. **B2 + B3** (reorder #2253 e AVX2 `tight`) — pequenos, viram flags de A/B. B2 já tem spike (paridade, default OFF).
3. **B4** se você joga com HW RT ligado; senão, pular.
4. **B8/B9/B10** — custo de CPU prep/streaming; são os que mais conversam com o seu log (prep ~6 ms).
5. **B14 async compute** em branch própria, com kill switch, só depois dos ganhos baratos. É o único item com chance de mexer em 1% lows de verdade, mas também o que mais pode quebrar.
6. **B15/B16** ficam para quando houver tempo de bancada; não são “fáceis”.

## Como validar

Mesmo método já usado: dois builds no launcher, mesma missão, bins de draws casados, janelas de 5 s, bootstrap nas medianas/p99 e no prep. Para itens com flag, um único exe com ON/OFF; para build profile, dois exes.

## Licença e estado

- MiniXS é **GPL-3.0-or-later**; Vodka também. Portar código com atribuição no `NOTICE` é compatível.
- O port do **#6560** está commitado neste branch, default OFF, com A/B de paridade em AMD Windows (RDNA4).
- O spike do **B14 async compute** está commitado neste branch como opt-in (`LARP_ASYNC_COMPUTE=1`, default OFF; `LARP_ONE_QUEUE=1` desliga), com fila COMPUTE real, listas/allocators/preludes compute-typed e barreiras sanitizadas (máscaras D3D12 corretas, ao contrário das do Vodka). A/B no mesmo exe (OFF vs ON, missão parada, bins de draws casados): **paridade** — mediana −0.60 ms IC [−3.50, +2.10], p99 +0.40 ms IC [−3.10, +3.80], prep −0.20 ms IC [−0.85, +0.40], sinais misturados nos bins; o default continua OFF.
- O spike do **B2 uploads ahead** (#2253) está neste branch como opt-in (`LARP_UPLOADS_AHEAD=1`, default OFF): os uploads de taken buffers, buffer objects e do fed heap (e as `pieces` com `LARP_OPT_COPY_BATCH=1`) vão à copy queue antes de `texture_send`, para a fila de cópia rodá-los enquanto a thread de submissão prepara as texturas; a fila da submissão continua esperando todas as cópias via `behind_copies`. A/B (baseline `191623` OFF na mesma missão vs ON `200714`, bins de draws casados): **paridade** — mediana −0.70 ms IC [−2.75, +2.65], p99 −1.00 ms IC [−4.50, +3.95], prep −0.15 ms IC [−0.70, +0.55], weighted bins +1.15/+0.16/+0.17 ms levemente a favor do baseline; o default continua OFF.
- Nenhum código do Vodka foi copiado até agora; as propostas acima são pontos de partida para port com atribuição.
