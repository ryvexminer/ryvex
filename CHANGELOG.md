# Changelog

## v1.18.0 (2026-12-30)

### Performance
Compared with the published v1.17.6 Linux program, default settings, same card
and same power limit on both sides. Each figure is the lower of two complete
v1.17.6 / v1.18 / v1.18 / v1.17.6 cycles, rounded down.

| Offline hashrate | RTX 3060 | RTX 4060 Ti | RTX 5060 |
|------------------|----------|-------------|----------|
| KawPoW           | +37%     | +15%        | +34%     |
| ProgPowZ         | +23%     | +7%         | +24%     |
| FiroPoW algorithm (offline; live FIRO shares pending) | +26% | +9% | +23% |

- These gains depend on the card and its power limit. RTX 3090 cards limited to
  220-260 W gained 7% to 15% on KawPoW in single-cycle checks. One RTX 2070
  showed no change in a short check.
- Pearl: at least 1.7 times (RTX 3060), 2.2 times (RTX 4060) and 2.8 times
  (RTX 5060) more accepted shares per minute, on one public pool at a fixed
  difficulty. The gain comes from a new default proof format (rank 128) that
  earns more pool credit per attempt. Raw attempts per second do not increase:
  they were about 2% lower on an RTX 3090 and 7% lower on an RTX 4060. A pool
  that announces its own rank keeps that rank.
- Pearl on RTX 50-series: a dedicated GPU path for this format adds about 7%.
- Autolykos2 and FishHash: no measured gain, and no regression observed.
- KawPoW: two optional settings, off by default, gained 2.3% in a one-hour
  comparison on a live pool with a single RTX 3070 under Windows. No other card
  has been measured. To turn them on, set the environment variables
  `RYVEX_KAWPOW_NEXT_PERIOD=1` and `RYVEX_KAWPOW_LOOKAHEAD=1` before starting
  Ryvex.

### Fixed
- Every fix of v1.17.7 is included: pool certificates, the 6 GB DAG limit, the
  hashrate watchdog and `dag_cache_save = false`.
- KawPoW and the FiroPoW algorithm keep their fast engine on NVIDIA drivers that
  refuse newly compiled kernels. Two RTX 4070 cards on driver 535 reached about
  43 MH/s on KawPoW in a short check, against about 4 MH/s with v1.17.6.
- A single-GPU KawPoW rig no longer copies its DAG for other cards that do not
  exist. That copy blocked startup for 93 seconds on an RTX 3070 and led to a
  pool disconnect.
- Ctrl+C now works while a DAG is being prepared, at startup and at an epoch
  change. Ryvex could stay frozen until the end of the preparation, more than a
  minute on an RTX 3060. Autolykos2 still finishes the table being generated,
  5 to 13 seconds depending on the card.
- A miner that saves its new DAG when it stops now says so, with the size and
  the time it took. A second Ctrl+C quits right away without saving; it was
  ignored before. No partial file is ever loaded by a later start.
- KawPoW no longer reuses an incomplete light cache file. A full disk, or a stop
  while this file was being written, left a partial file that later starts
  accepted. The DAG was then wrong and its check still passed, so shares could be
  rejected until the next epoch. v1.17.7 is affected too; there, `--flush-dag`
  removes the file.
- Linux: Ctrl+C while a kernel is being compiled no longer skips the normal
  shutdown or crashes the program. This could also happen during mining.
- The time spent preparing a DAG no longer counts as pool silence. When it lasted
  more than 90 seconds, Ryvex closed a working connection and came back about one
  second later. v1.17.7 is affected too.
- KawPoW and FiroPoW always prepare the DAG of a new epoch before they mine it.
  When the first block of an epoch arrived while a share was handled, or with a
  reconnection, Ryvex mined it with the former DAG until the next block. When it
  arrived during the first DAG preparation, this lasted until the following
  epoch. The GPU then worked for nothing. The default KawPoW engine drops these
  wrong results before they reach the pool; the slower fallback engine does not
  check them all. v1.17.7 is affected too.
- KawPoW and ProgPowZ no longer refuse every DAG above 6 GB, whatever the card.
  Ravencoin passes that size at block 4,807,500, around March 2027, and mining
  would have stopped on all cards, 12 and 24 GB models included. Ryvex now
  compares the DAG with the memory available on the card. A card that is too
  small gets a message with the memory needed and the memory available.
- A long DAG preparation at an epoch change no longer triggers the hashrate
  watchdog. When it lasted more than about 48 seconds, Ryvex restarted the GPU
  as soon as the DAG was ready and prepared it again. v1.17.6 is affected too.
- Pearl now identifies itself before it subscribes, as some pools require. One
  such pool refused v1.17.6.
- Pearl shares that finish just after a job update on the same block are now
  submitted under their original job instead of being dropped as stale.
- KawPoW and the FiroPoW algorithm no longer lose results when one GPU launch
  finds more solutions than its buffer can hold.
- GPU memory copies are now ordered before the kernels that read them. The
  previous order caused intermittent wrong results in Pearl GPU tests.
- An algorithm that is missing from the installed build, including one requested
  with `--gpu-algo`, now stops with a clear error before mining starts.
- `--no-api` no longer contacts the online price services.
- HiveOS can install the package from a Flight Sheet. HiveOS reads the miner name
  from the archive name, and the former name was refused. The archive is now
  `ryvex-1.18.0_hiveos.tar.gz` and the miner name is `ryvex`.
- HiveOS shows the hashrate again. The HiveOS agent asked for the statistics
  without a port number and displayed 0. The port set in `h-manifest.conf` is now
  the one used by both the miner and the statistics.
- HiveOS lists only the cards that mine, each with its own slot number.

### Changed
- HiveOS no longer saves the DAG when the miner stops. HiveOS closes a miner after
  15 seconds, too early to write several GB, so every stop took 15 seconds and
  the file was lost. To save it anyway, for example with a fast disk, write
  `[mining]` then `dag_cache_save = true` in the extra config of the Flight
  Sheet. Linux and Windows are unchanged.
- The four IronFish launchers are removed: the HeroMiners addresses they used no
  longer exist. The FishHash algorithm and the IRON choice of guided setup stay.
  Setup and the `--help` example still contain the former address, so give the
  address of your own pool with `--pool` or `--setup-pool`. The README shows the
  commands and how to check the address in use.
- Benchmark reports use format version 4. They count completed work, state the
  unit, identify the program that ran, and leave the energy field empty when
  power readings do not cover the whole measurement.

### Validation
- Tested on Linux with one card per generation, with earlier v1.18 builds. The
  GPU kernels for those cards are unchanged in this version. The program code
  that launches them has changed since these tests.
- Short pool runs of v1.18 builds had shares accepted on KawPoW, ProgPowZ, Pearl
  and Autolykos2.

### Still to be qualified
- Windows: in offline runs of one minute or less, on one RTX 3070, an earlier
  v1.18 build reached about 24 MH/s on KawPoW, 23.5 MH/s on ProgPowZ, 140 MH/s
  on Autolykos2, 33 MH/s on FishHash and 120 MH/s on Pearl. These runs were not
  compared with an earlier version. The FiroPoW algorithm needs a card with
  10 GB: it stopped with a clear message. Another earlier v1.18 build gained
  28% on KawPoW and 17% on ProgPowZ over v1.17.6 on the same card.
- HiveOS: this version has not been run on a real HiveOS rig.
- Power efficiency: no gain is claimed.
- Long-run stability, and accepted-share validation on FishHash and FIRO.
- Multi-GPU: only short KawPoW and Pearl runs on two cards.
- ProgPowZ: one 15-minute pool run had 11 shares accepted and 2 refused as
  duplicates. A later 5-minute run had none; the cause is not known.
- These results do not promise profitability or pool income.

## v1.17.7 (2026-12-27)

### Security
- Pool connections that use TLS (`stratum+ssl://` or `tls = true`) could accept
  a forged certificate. The private keys of some emSign certificate authorities
  are public, and Ryvex still trusted the emSign root above them. Someone able
  to intercept your network traffic could pose as your pool, then read or change
  what the miner exchanges with it, including the wallet address and the shares.
  This version removes that root and refuses the affected certificates.
  (CVE-2026-111943, RUSTSEC-2026-0381, RUSTSEC-2026-0382)
- On the same connections, someone on the network could remove the extra
  protection against future quantum computers from a later connection attempt.
  Traffic stayed encrypted. (CVE-2026-123611, RUSTSEC-2026-0349)
- Affected versions: every published version up to and including v1.17.6, on
  Linux, HiveOS and Windows. The development-fee connections also use TLS and
  are affected too.
- Connections without TLS never had certificate protection. They remain
  unencrypted, and this update does not change that.
- What to do: update to v1.17.7. No configuration change is needed. Keep
  `ssl_verify = true`, which is the default.

### Fixed
- KawPoW and ProgPowZ refused every DAG above 6 GB, whatever the card. Ravencoin
  passes that size at block 4,807,500, around March 2027, and mining would have
  stopped on all cards, 12 and 24 GB models included. Ryvex now compares the DAG
  with the memory available on the card. A card that is too small gets a message
  with the memory needed and the memory available. Every version up to v1.17.6
  has the old limit.
- A long DAG preparation at an epoch change no longer triggers the hashrate
  watchdog. When it lasted more than about 48 seconds, Ryvex restarted the GPU
  as soon as the DAG was ready and prepared it again. A slow card could repeat
  this without mining. v1.17.6 is affected too.
- With a single graphics card, KawPoW wrote the DAG file to disk even with
  `dag_cache_save = false`. Ryvex now respects this option. When several cards
  mine KawPoW, the first one still writes the file so that the others can load it.

### Changed
- Other third-party libraries move to fixed versions. Ryvex does not call the
  functions named in their security notices.
- A date library that is no longer maintained is replaced. Log times, report
  file names and report fields keep the same format.
- GPU kernels and default settings are the same as in v1.17.6.

### Known issues
- The HiveOS package does not work from a Flight Sheet. HiveOS refuses the
  installation because of the archive name. If you install the package by hand,
  Ryvex mines but HiveOS shows a hashrate of 0. v1.17.6 has the same two
  problems. The Windows and Linux packages are not affected.

## v1.17.6 (2026-09-20)

### Fixed
- A HiveOS rig could sit at 0 H/s without any error. The HiveOS adapter wrote a
  partial `[dashboard]` table while the miner required every field of that
  table, so the packaged binary stopped on a configuration parse error before
  mining started and nothing listened on the API port. Every field of that
  table is now optional, the adapter always writes an explicit port, and the
  packaging step loads the generated configuration with the packaged binary
  before it is allowed to produce an archive.
- The HiveOS archive published with v1.17.5 is replaced by this one. HiveOS rig
  operators running that package should update.

## v1.17.5 (2026-09-20)

### Fixed
- The FiroPoW benchmark now derives its epoch from the block height with the
  FiroPoW epoch length. The compiled kernel and the reference it is checked
  against were previously prepared for two different epochs, so the benchmark
  rejected a correct fast kernel and fell back to the embedded engine. Affected
  cards reported about a tenth of the rate the same hardware reaches.
- Benchmark reports written for an auto-tuned host now carry the corrected
  FiroPoW rate, so the miner no longer down-weights that algorithm from an
  understated measurement of its own hardware.

## v1.17.4 (2026-09-19)

### Fixed
- A second graphics card that reuses the same compiled FiroPoW kernel no longer
  skips its own safety check: each card now proves the runtime-compiled kernel
  against the reference implementation before it is allowed to mine with it.
- When that check fails on one card, the miner now discards the compiled kernel
  and its stored proof together, and returns that card to the embedded clean
  engine instead of keeping a kernel that was never proven on that card.
- A card that failed to compile the runtime kernel no longer keeps a stale proof
  that would let a later kernel of the same shape skip its safety check.

## v1.17.3 (2026-09-18)

### Fixed
- Both KawPoW and ProgPowZ now run their published fast GPU kernels by default,
  restoring the hashrate measured on the reference cards. The previous package
  selected the slow interpreted clean kernels, so shipped rigs mined roughly
  seven to ten times below the rate the same hardware reaches.
- A host whose runtime CUDA compiler cannot build or load the fast clean kernel
  no longer stops its GPU worker: KawPoW and ProgPowZ keep mining through the
  embedded clean module, and both now name the slow engine on the console, where
  the default logging level would otherwise have left a rig silently running at
  about a tenth of its capacity. KawPoW probes the fast kernel again after a
  short delay instead of staying slow until the next GPU restart; ProgPowZ
  falls back once per CUDA context and picks the fast kernel up again on a
  fresh context.
- The ProgPowZ capability string now names the clean module that release builds
  really embed, and the release gate now requires exactly that string, so it no
  longer accepts an unverifiable claim.

## v1.17.2 (2026-09-18)

### Fixed
- Shares found on the first job after a pool reconnect or failover are now submitted instead of being miscounted as stale.
- Config files stay owner-private after every save; interrupted saves leave the previous file untouched and concurrent saves no longer collide.
- Encrypted credentials are rejected at startup when the decryption key is missing or wrong, instead of ciphertext being used as an active token.
- Profit estimates expire after a defined freshness window: difficulty, network hashrate, and price are tracked separately, and an empty pool response no longer resets the estimate age shown in the dashboard.
- The dashboard fleet view stays responsive while other rigs are slow and no longer drops healthy rigs because one rig exceeded the refresh budget.
- Ambiguous HTTP requests are rejected before any control command executes.
- The publication evidence gate opens every report and binds it to the exact packaged binary; a missing, tampered, wrong-platform, or failed report can no longer pass, and publication requires passed GPU validation per binary.
- Support reports now describe the effective algorithm, pool, and wallet from command flags even when no config file is present.
- The integrated dashboard no longer stacks overlapping fleet refreshes, and fleet collection stays inside a short global time budget.
- Install docs now distinguish free GPU memory from card size, and no longer tell operators to publish the local dashboard on every network interface.
- Publication now requires a matching evidence provenance manifest; a missing, skipped, stale, or mismatched report cannot pass as success.
- Pearl hashrate is now reported in proof attempts per second, comparable with pool-side rates, instead of internal tile work units that inflated the display.

### Changed
- First-run troubleshooting for missing GPU/driver, insufficient free memory, remote access, and CLI-flag support reports is tracked in docs/troubleshooting.md.

## v1.17.1 (2026-09-16)

### Fixed
- Linux and HiveOS release builds now stop when required CUDA modules are
  missing instead of silently producing a CPU-only package.
- Release packaging validates the runtime capabilities before signing and
  binds supplied Windows capability reports to the exact packaged binary.

### Validation
- The CUDA-enabled Linux program was built with CUDA 12.8 and completed a
  short offline execution check on an NVIDIA RTX 3070.
- This validates release integrity and startup on that test hardware only; it
  does not claim profitability, every GPU architecture, or multi-GPU support.


## v1.17.0 (2026-09-16)

### Changed
- Consolidated the v1.17 release candidate control and benchmark evidence paths.
- Kept the release surface CLI-only while the desktop GUI remains paused.

### Validation
- The locked CLI workspace check and test suite pass on the official server candidate.
- The Windows CUDA Pearl offline validation and isolated runner contract checks pass.
- A strict offline Vast campaign measured all six active algorithms on two Ada SM89 GPUs
  with positive per-GPU rates for 150 seconds; live and comparative checks remain separate.


## v1.16.1 (2026-07-24)

### Fixed
- Config-less mining: `ryvex --algo <algo> --pool <url> --wallet <addr>` now runs directly without a `config.toml`, like every other miner. When all three flags are present, Ryvex builds an in-memory config from the CLI identity instead of refusing to start; nothing is written to disk and `--first-run-setup` remains the persistence path. The refusal is kept (with the CLI trio now mentioned) when the wallet is missing.

## v1.16.0 (2026-07-23)

### Added
- Pearl/NoisyGEMM multi-GPU work coordinator: independent workers now partition work leases instead of repeating the same window/salt sequence.
- Multi-GPU dev-fee nonce partition: user and dev-fee nonce streams are partitioned across GPU workers for 2/4/8 topologies with disjoint seeds, standard extranonce placement, and reconnect reseeding.
- ProgPowZ release-safe clean-room CUDA path: a provenance-safe replacement for the excluded legacy kernel, compiled only in release-safe builds, with a 16-lane warp-cooperative search that reduces SM86 register usage from 128 to 106 and stack from 3,120 B to 224 B.
- FiroPoW release-safe CUDA integration: the authorized clean kernel and harness are integrated into the release-safe build while the legacy kernel remains excluded. FiroPoW dev fee is 1%; live FiroPoW pool validation is pending.
- ProgPowZ shipped-module embedding: the normal CUDA module is loaded from embedded bytes rather than a filesystem path, with CUDA availability bound to the module cfg.
- FishHash queued-grid multiplier: checked host-side `FISHHASH_QUEUED_GRID_MULTIPLIER=16` setting after an offline A/B/A confirming +49.4% hashrate on SM86.
- Pearl reference-release freshness policy: H2H reference versions now bind exact release markers and asset checksums through package, preflight, controller, and A/B/A metadata.
- Generic H2H evidence rail: manifest v3 binds every campaign to an exact reference version, comparison basis, pool route, fee status, source archive, and A/B/A metadata across Ampere SM86, Ada SM89, and Blackwell SM120.
- Competitive evidence ledger: strict 288-cell matrix across 6 algorithms, 3 architectures, 1/2/4/8 GPU topologies, pool/solo, and stock/best-stable-same-power profiles.
- NoisyGEMM runtime alias normalization: `noisygemm` and `noisy-gemm` resolve to the registered `pearl` key.

### Changed
- ProgPowZ clean search rewritten as warp-cooperative 16-lane layout with +330.7% hashrate and +240.8% efficiency improvement over the serial clean oracle on SM86.
- Autolykos2 CUDA hot path optimized with 32-bit wrapped index-window extraction and header32 word-reuse, narrowing the Ada SM89 gap to -3.6%.
- Historical v1.16 Pearl Ampere same-pool H2H: 2x RTX 3060 median 73.0 TH/s vs 70.3 TH/s reference (+3.9%), 1x RTX 3070 58.0 TH/s vs 54.0 TH/s (+7.5%). This does not establish current v1.17 RC competitiveness.
- ProgPowZ Blackwell SM120 offline benchmark: 2.79 MH/s, 117.6 W, 23.7 kH/W on release-safe clean CUDA.

### Fixed
- Independent CLI worker registries no longer repeat the same Pearl window/salt sequence across multi-GPU workers.
- Dev-fee Stratum transport hardened: SSL-only for ZANO/ProgPowZ dev pools after audit S-1 found cleartext wallet leakage on TCP endpoints.
- FiroPoW dev-fee TLS routes corrected: two invalid FIRO strict-TLS routes replaced with publicly trusted rplant endpoints.
- Stratum client tries resolved pool addresses with short per-address timeouts so dead pool IPs do not consume the whole connection window.
- `stratum+tcp://` URLs now override stale `tls = true` config; `stratum+ssl://` forces TLS on regardless of the `tls` field.

## v1.15.1 (2026-06-18)

### Fixed
- Aligned GUI package and Tauri metadata with the v1.15.1 release line.
- Replaced the GUI seed config's currency-specific electricity setting with the neutral USD default while preserving legacy config compatibility.
- Classified Pearl/LuckyPool stale-share `msg` responses as stale timing events and simplified the live CLI message.

### Release hygiene
- Added a Windows package privacy gate for local user paths, local account names, and PDB references in packaged binaries.
- Added third-party notices for release compliance.

## v1.15.0 (2026-06-16)

### Added
- **Pearl (PRL) mining** on NVIDIA Ampere GPUs (RTX 30 series), selectable with `-a pearl`. Includes the coin profile, pool preset, one-command setup, and the mandatory 1% dev fee over SSL.

### Improved
- Pearl hashrate raised about 11% on RTX 30 series, with a steadier wall rate.
- Hashrate and pool difficulty now auto-scale their units (up to TH/s and PH) for high-difficulty algorithms.

### Fixed
- Pearl: accepted-share difficulty and luck now display correctly with proper units, and the new-block line shows the coin tag without an unused epoch field.
- All dev-fee routes now use SSL/TLS so the dev wallet is never sent in cleartext.
- Zano: fixed duplicate-share rejections that could occur when the dev fee shared a pool with your own wallet.
- DAG-less algorithms (Pearl) no longer print spurious "Generating DAG" messages.

### Validation
- Fresh accepted-share runs verified for every public algorithm before this release.
- Security, protocol, and UX review of the release candidate before packaging.

## v1.14.2 (2026-05-28)

### Fixed
- Stop mining immediately when DAG or dataset preparation fails instead of continuing with invalid hashrate output.
- Surface the exact dataset preparation failure in the CLI and set the shared stop flag so deterministic VRAM failures do not restart repeatedly.

### Validation
- Added a regression guard that requires dataset preparation failures to stop the worker before hashing.
- Re-ran the all-algorithm public v1.14.1 regression matrix before this hotfix: KawPoW/RVN, Autolykos2/ERG, FishHash/IRON, ProgPowZ/ZANO, and FiroPoW/KIIRO passed local CUDA benchmark checks under the recorded PL60 profile.
- Verified FIRO epoch 650 validation on the RTX 3070 test machine now fails closed with an insufficient-VRAM message instead of displaying fake hashrate.

## v1.14.1 (2026-05-28)

### Fixed
- Enforced the standard 1% commercial dev fee on public FiroPoW mining routes.
- Added separate FIRO and KIIRO dev-fee wallets and pool bundles so FiroPoW does not run as a free public algorithm.
- Routed FiroPoW dev-fee selection by algorithm and coin profile so KIIRO uses its own route instead of the FIRO route.

### Validation
- Added regression tests that require FiroPoW dev-fee wallets, pool bundles, startup banner reporting, and coin-specific route selection for FIRO and KIIRO.
- Kept public performance wording conservative: KIIRO has short accepted-share validation, while FIRO remains a compatible validation profile pending longer FIRO pool evidence.

## v1.14.0 (2026-05-27)

### Release status
- Withdrawn and superseded by v1.14.1 before normal rollout. Do not use v1.14.0 packages.

### Added
- Added FIRO/FiroPoW as a controlled pool-test preparation path.
- Added a placeholder-only FIRO setup preset and launcher for the WoolyPooly TCP route that passed Ryvex preflight.
- Added FIRO job parsing, setup validation, API coin tags, and dashboard labels so preflight and capture runs report the intended coin and algorithm.
- Added FIRO Stratum capture and fixture guards for subscribe, authorize, difficulty, extranonce/session updates, and two notify messages without submitting work.

### Validation
- Added FIRO algorithm tests for metadata, registry exposure, bounded CPU reference hashing, result records, reference vectors, and CUDA guardrails.
- Added FIRO config, launcher, release-surface, and Stratum protocol tests that keep wallets placeholder-only and block overclaiming before live pool validation.
- Validated the packaged FIRO TCP preflight route through DNS, TCP, authorization, and first-job parsing without mining; additional endpoints remain internal transport/protocol candidates, not release launchers.

### Notes
- Superseded by v1.14.1.

## v1.13.0 (2026-05-26)

### Changed
- Centralized the pool miner identity string and send `Ryvex/<version>` on Stratum subscribe paths so compatible pools can display Ryvex by name.
- Send the same `Ryvex/<version>` miner agent as EthProxy login metadata for ProgPowZ/ZANO pools using pool-compatible top-level `agent` and `worker` fields, with an automatic retry using the historical two-parameter login if a pool rejects the extension.

### Validation
- Added Stratum protocol tests for the miner agent format on standard and NiceHash subscribe paths.
- Added EthProxy request and connection tests for the agent login shape and legacy-login fallback.
- Validated short login/getWork probes with the agent metadata on five configured ZANO pool endpoints without submitting shares, then matched the LuckyPool-recognized ZANO login metadata shape.
- Validated a live LuckyPool ZANO run after the release-version bump with 10 accepted shares, no rejected shares reported, and pool API recognition as `Ryvex/1.13.0`.

## v1.12.0 (unreleased)

### Changed
- Added a package-only release publisher mode so signed Windows, Linux, HiveOS archives and `SHA256SUMS.txt` can be regenerated locally without GitHub credentials or release creation.
- Added a documented `dist/` retention policy and a non-destructive checker for final release artifacts, checksums, verification assets, and publication evidence.
- Added a release package content checker for Windows, Linux, and HiveOS archives.
- Added a release readiness checker that combines retention, package contents, archive checksum verification, release-script syntax checks, and optional release-launcher tests into one verdict.
- Added a GitHub release asset checker that verifies remote asset names, sizes, upload state, download counts, and optional public download URL health.
- Updated the release workflow so future package, deploy, and monitor phases use the readiness and remote verification gates.
- Cleaned public workflow wording to keep market-miner comparisons generic and avoid profitability framing.
- Translated legacy French workflow notes to English in the public workflow.

### Validation
- Added a release-script regression test that keeps package-only completion before GitHub token lookup.
- Added a regression test that keeps the `dist/` retention checker non-destructive and aligned with the documented policy.
- Added a regression test that keeps the release package content checker aligned with platform package expectations.
- Added a regression test that keeps the release readiness checker wired to all local release gates.
- Added a regression test that keeps the GitHub release asset checker aligned with remote asset expectations.

## v1.11.0 (2026-05-26)

### Changed
- Added public ProgPowZ/Zano mining support through the `progpowz` algorithm.
- Added EthProxy/getWork login, work polling, and submit handling for Zano pools.
- Added ZANO first-run setup presets, config examples, release launchers, and dev-fee routing.
- Expanded ZANO release presets to HeroMiners, AlphaPool EU, WoolyPooly, LuckyPool, and Cedric Crispin.
- Added a per-period NVRTC ProgPowZ hot path; RTX 3070 validation improved from ~1.31 MH/s to ~23-25 MH/s live.
- Normalized `zano:` wallet URI prefixes before EthProxy pool login.
- Tightened release hygiene and deterministic parser checks around the new protocol path.

### Notes
- HeroMiners ZANO live validation passed on 2026-05-25 with 2 accepted shares and 0 rejected shares.

## v1.10.0 (2026-05-25)

### Added
- Added pool preflight diagnostics that report endpoint, TLS, authentication, and GPU readiness before mining starts.
- Added troubleshooting and compatibility notes for common first-run connection and launcher setup issues.

### Changed
- Refreshed bundled endpoint reliability for supported algorithms.
- Refreshed launcher and configuration defaults used by first-run setup.

### Fixed
- Improved endpoint selection reliability when multiple bundled connection modes are available.
- Made first-run diagnostics clearer when a pool, TLS, wallet, or driver setting needs attention.

### Notes
- No mining kernel changes.

## v1.9.0 (2026-05-24)

### Added
- Added public download verification documentation covering archive checksums and extracted binary signatures.
- Added the Ryvex Ed25519 public key as a public verification asset.
- Added a release signature verifier script for `ryvex.sig`.
- Added a public RVN/KawPoW benchmark pack and RVN pool compatibility matrix.

### Changed
- Updated antivirus guidance to verify downloads before creating exclusions.
- Updated release packaging to include and upload public verification assets.

### Notes
- No mining kernel changes.
- No dev-fee logic changes.

## v1.8.1 (2026-05-23)

### Fixed
- Aligned `Luck` with pool-style effort semantics: `100%` is expected work, lower is luckier, and higher means more work than expected.
- Kept accepted share `diff` visible without using unusually strong share difficulty to inflate the Luck value.
- Updated terminal, session summary, and local dashboard wording so Luck has one consistent meaning.

### Validation
- Live Ravenminer SSL validation passed for the corrected Luck display with accepted shares and zero rejects.

### Notes
- No mining kernel changes.
- No dev-fee logic changes.
- No privileged GPU overclocking or admin-only controls were added.

## v1.8.0 (2026-05-23)

### Added
- Added a runtime health verdict in `/api/stats` so Ryvex can explain whether mining is warming up, healthy, affected by pool display lag, or needs attention.
- Added matching health wording to the terminal session summary, local dashboard, and support reports.
- Added support-report health context to the dashboard diagnostics endpoint.

### Changed
- Pool-effective hashrate now uses pool-assigned accepted-share credit instead of lucky best-share difficulty.
- Stale timing responses such as `job not found` are treated as timing/stale events instead of actionable low-difficulty failures.
- Updated the GUI Ravenminer TCP preset to the current TCP endpoint while keeping the SSL preset on `13838`.

### Validation
- Live Ravenminer SSL validation passed with accepted shares, zero rejects, zero stale shares, no GPU restarts, and a final `healthy` verdict.

### Notes
- No mining kernel changes.
- No dev-fee logic changes.
- No privileged GPU overclocking or admin-only controls were added.

## v1.7.3 (2026-05-22)

### Fixed
- Added `--password <PASSWORD>` as a visible alias for the existing `--pass <PASSWORD>` pool password option.
- Added a preflight regression test so the alias remains accepted before mining starts and does not print the password value.

### Notes
- No mining kernel changes.
- No Stratum behavior changes.
- No dev-fee logic changes.

## v1.7.2 (2026-05-22)

### Fixed
- Fixed HiveOS packaging so `ryvex.sig` is generated from the exact Linux binary placed inside the HiveOS archive.
- Updated the release publisher to rebuild HiveOS after signing the canonical Linux binary, before checksums are generated.
- Added a regression test to prevent stale HiveOS signatures from being shipped again.

### Notes
- No mining kernel changes.
- No dev-fee logic changes.
- This hotfix replaces the v1.7.1 HiveOS package, whose signature did not match the packaged binary.

## v1.7.1 (2026-05-22)

### Fixed
- Fixed Linux and HiveOS release packaging validation so packaged binaries stay executable.
- Fixed HiveOS release packaging so the miner signature is included with the binary.
- Disabled the stale tag-triggered GitHub release workflow path that could publish incomplete no-CUDA archives.
- Clarified checksum instructions for archive-level SHA-256 verification.

### Notes
- No mining kernel changes.
- No dev-fee logic changes.
- This is a packaging and release-safety hotfix for v1.7.0.

## v1.7.0 (2026-05-21)

### Added
- Added `--support-report` and `--support-report-output <PATH>` as the friendly support export command.
- Added an explicit support-report schema and privacy summary to redacted troubleshooting reports.

### Changed
- Dashboard support export now downloads `ryvex-support-report-*.json` and labels the action as a support report.
- Kept `--diagnostics` and `--diagnostics-output` as compatibility aliases for existing scripts.
- Updated version metadata for the v1.7.0 support report release.

### Notes
- No mining kernel changes.
- No dev-fee logic changes.
- Support reports are still redacted and should be reviewed before sharing.

## v1.6.0 (2026-05-21)

### Added
- Added a shared pool catalog for setup presets and release launcher validation.
- Added catalog coverage tests so every release pool preset resolves through first-run setup.

### Changed
- Release launcher validation now uses the same pool matrix as first-run setup instead of duplicating pool URLs.
- Updated version metadata for the v1.6.0 pool reliability release.

### Notes
- No mining kernel changes.
- No dev-fee logic changes.
- Pool URLs are not changed in this release; v1.6.0 reduces future drift risk.

## v1.5.1 (2026-05-21)

### Fixed
- Hardened release publishing so prepared versions, changelogs, keys, docs, and archives are validated before GitHub upload.
- Fixed HiveOS stats version reporting so packaged releases do not report a stale miner version.
- Added release-script line-ending guards to prevent Bash scripts from breaking on Windows checkouts.

### Changed
- Release Docker builds now use Rust 1.94.1 and Cargo.lock.
- GitHub release uploads now fail closed, retry transient errors, and verify uploaded asset sizes.
- Publishing no longer mutates source version files during release.

### Notes
- No mining kernel changes.
- No protocol behavior changes.

## v1.5.0 (2026-05-21)

### Added
- Added one-command first-run setup for RVN, ERG, and IRON.
- Added generated Windows and Linux launch files that match the generated config.
- Added preflight diagnostics to validate config, GPU detection, and pool settings before mining.
- Added first-run documentation for setup, preflight diagnostics, launchers, and redacted support reports.

### Changed
- Repositioned the release notes and README around usability instead of tuning or speed claims.
- Updated public examples to prefer setup-generated configs and launchers over manual edits.
- Kept manual config examples generic and prefix-explicit with `stratum+ssl://` or `stratum+tcp://`.

### Notes
- No mining kernel changes.
- No dev-fee logic changes.
- Preflight mode does not mine or submit shares.

## v1.4.1 (2026-05-21)

### Added
- Added release launch scripts for Autolykos2 and FishHash.
- Added an automated release-launcher test that blocks stale pool ports and prefix-less pool URLs.

### Changed
- Updated release packaging so every `.bat` and `.sh` launcher is included.
- Updated public pool examples to use explicit `stratum+tcp://` or `stratum+ssl://` prefixes.

### Fixed
- Fixed stale RVN launch script endpoints.
- Fixed the default RVN TCP config example port.

## v1.4.0 (2026-05-21)

### Added
- Added kernel-only KawPoW autotune profiles saved from benchmark JSON reports.
- Added `--autotune-profile-create`, `--from-benchmark`, `--autotune-profile-list`, and `--autotune-profile`.
- Added live profile monitoring with rollback to baseline launch settings on sustained validation failure, CUDA faults, or GPU worker restarts.
- Added profile validation status to `/api/stats` under `autotune_profile`.

### Changed
- Kept default live mining behavior unchanged unless an autotune profile is explicitly selected.
- Documented that autotune profiles adjust Ryvex launch settings only.

## v1.3.2 (2026-05-21)

### Added
- Added a local web dashboard diagnostics export button.
- Added `/api/diagnostics` for authenticated HTTP API diagnostics export.

### Changed
- Reused the same redaction model for CLI, dashboard, and HTTP diagnostics.

## v1.3.1 (2026-05-21)

### Added
- Added `--diagnostics` to write a redacted JSON support report and exit.
- Added `--diagnostics-output <PATH>` for choosing the diagnostics report path.

### Changed
- Updated the default RVN TCP example port.

### Fixed
- Redacted wallets, pool passwords, dashboard API keys, API tokens, webhook URLs, and sensitive log lines from diagnostics output.

## v1.3.0 (2026-05-21)

### Added
- Added benchmark-mode KawPoW grid autotune with fixed live-mining defaults.
- Added benchmark JSON autotune reporting for tested candidates, scoring, and selected launch settings.

### Changed
- Kept live mining on fixed launch settings unless the user manually applies benchmark guidance.
- Updated validation guidance to emphasize stability checks before changing launch settings.

### Fixed
- Prevented autotune candidate changes from reusing stale CUDA ping-pong state.
- Preserved exact nonce accounting when applying benchmark launch plans.

## v1.2.0 (2026-05-20)

### Added
- Added benchmark JSON reports for machine-readable device, power, efficiency, and duration data.
- Added KawPoW tuning configuration foundations with stable defaults.

### Changed
- Hardened Stratum request tracking, authorization handling, stale-job draining, and submit response accounting.
- Improved power and efficiency accounting in CLI output and the HTTP API.
- Refined KawPoW NVRTC cache keys and launch planning while keeping stable compiler defaults.

### Fixed
- Kept KawPoW target uploads stream-local in the ping-pong CUDA path.
- Preserved stable KawPoW defaults after live validation.

## v1.1.2 (2026-05-19)

### Fixed
- Stabilized KawPoW CUDA recovery after watchdog or fatal context errors by rebuilding GPU state safely.
- Fixed a dev-fee side-channel polling path that could reduce live mining work after the dev-fee connection opened.
- Restored CUDA context binding before KawPoW NVRTC mining and DAG operations after async waits.
- Hardened DAG cache verification so bad disk cache data is deleted and regenerated automatically.

## v1.1.1 (2026-05-19)

### Fixed
- Hardened Stratum log redaction so wallet, password, token, and submit data are not leaked by raw protocol logs.
- Hardened pool target parsing for malformed or oversized Stratum targets.
- Fixed startup ordering for an alternate KawPoW Stratum dialect when `mining.notify` arrives before `mining.set_difficulty`.
- Preserved raw FishHash pool targets during dev-fee mining fragments.
- Stabilized dev-fee fragment timing so the configured fee percentage is exact.
- Improved GUI benchmark parsing for ANSI-colored decimal power output.

### Changed
- Updated Ravencoin pool examples and launch scripts to current public ports.
- Improved CI and local English-only guard rails for shipped files.
- Avoided embedding HTTP API tokens in rendered dashboard HTML.

## v1.1.0 (2026-05-16)

### New algorithms
- Added Autolykos2 support for Ergo.
- Added FishHash support for IronFish.

### Features
- Added standalone web dashboard on port 8081.
- Added session economics via `/api/stats`.
- Added multi-coin per-pool configuration with `coin` and `api_url` overrides.
- Added multi-epoch DAG regeneration and disk caching.

### Stability and fixes
- Added connection timeout handling for side-channel connections.
- Rebuilt datasets after GPU context reinitialization.
- Corrected Autolykos2 share target handling.
- Kept FishHash burst ranges disjoint across kernel launches.
- Normalized Autolykos2 and FishHash pool difficulty display.
- Improved Stratum latency measurement for concurrent submits.
- Added effective minimum share difficulty display.

### Compatibility
- NVIDIA GPUs from Pascal through current CUDA architectures.
- AMD support remains in progress and is not enabled in this release.

## v1.0.1 (2026-04-18)

### Runtime
- Improved DAG startup and disk-cache handling.
- Added native SASS compilation for supported NVIDIA architectures.
- Added CUDA context caching.
- Added header and target upload caching.
- Added NVRTC dual-kernel rolling cache for period changes.
- Improved socket-level pool latency measurement.

### Stability
- Added graceful shutdown handling.
- Added circuit breaker recovery.
- Added DAG coordinator timeout handling for multi-GPU runs.
- Added stale-share detection before submission.
- Added cleanup of old DAG cache files.
- Added config validation for silence timeout bounds.

### Quality
- Refactored the CLI into focused modules.
- Added integration tests for Stratum, pool parsing, and config.
- Cleaned compiler warnings.
- Added DAG generation progress display.

### Fixes
- Deferred DAG cache save to shutdown.
- Prevented incomplete DAG cache files with atomic temp-file rename.
- Persisted light cache to disk.
- Restored session summary ANSI colors.
- Removed dead heap allocations in ping-pong readback.

## v1.0.0 (2026-04-16)

### Initial release
- Added KawPoW mining with NVRTC runtime-compiled kernels.
- Added GPU-aware kernel tuning by CUDA architecture.
- Added DAG disk cache.
- Added double-buffered kernel pipeline.
- Added pool failover with automatic reconnection.
- Added TLS/SSL pool connections.
- Added Stratum V1 with extranonce subscribe.
- Added 1% dev fee.
- Added thermal protection with configurable thresholds.
- Added watchdog recovery.
- Added GPU crash recovery.
- Added encrypted wallet storage.
- Added web dashboard.
- Added detailed session summary on exit.

### Requirements
- NVIDIA GPU with CUDA support.
- NVIDIA driver 525.x or newer.
- Windows 10/11 x64 or Linux x64.
