# cpuminer-rplant

A high-performance CPU miner for the [pool.rplant.xyz](https://pool.rplant.xyz) algorithms.

**Version 6.0.27**

- **No dev fee — 0%.** The miner mines only to your wallet.
- Every CPU algorithm of the pool, from RandomX and its forks to yespower, yescrypt and GhostRider.
- Multi-socket and many-core machines (EPYC, Xeon) are first-class: threads are planned per L3 cache.
- The nearest working stratum is picked automatically — you only give the port.

## What's new in 6.0.27

- **rx/epic** — Epic Cash (EPIC) with the coin's own stratum (aliases `randomepic`, `randomx/epic`). Epic
  alternates RandomX, ProgPoW and Cuckatoo blocks; on the heights the CPU does not mine, it mines the coin of
  the next `-a` section instead (see [Several pools and dual mining](#several-pools-and-dual-mining)).
- **rx/grox** — Grox (GROX) (aliases `randomgrox`, `randomx/grox`, `grox`).
- **mercahash** — Mercatura (MCA), MercaHash V2.
- **rx/2** — Zycord (ZCD), stock RandomX v2, now listed in `--help`.
- Pools are given in sections: each `-a` starts one, followed by its `-o -u -p` (like SRBMiner).

Earlier in the 6.0 line: rx/opca (Opacra) in 6.0.26, verushash (Verus, Nerbus) in 6.0.24, rx/gnr (Genoryn) in
6.0.23, yespowerksh (Korsh) in 6.0.21, rx/2b (ConnectCoin, Kadikama) and rx/arq (Privacy Data Coin) in 6.0.19,
towerwalk (Jetsam) and rx/zecnero (Zecnero) in 6.0.17, poscan (Numen) and isochron (Plaine) in 6.0.16.

## Downloads

Pick the archive for your system on the [Releases](../../releases) page:

| Archive | System |
|---|---|
| `cpuminer-rplant-linux-x64-<version>.tar.gz` | Linux x86-64 (static, any distribution) |
| `cpuminer-rplant-linux-arm64-<version>.tar.gz` | Linux ARM64 (static) |
| `cpuminer-rplant-win-x64-<version>.zip` | Windows x64 (WinRing0 driver for the MSR mod included) |
| `cpuminer-rplant-mac-x64-<version>.tar.gz` | macOS Intel |
| `cpuminer-rplant-mac-arm64-<version>.tar.gz` | macOS Apple Silicon |
| `cpuminer_rplant-<version>hive.tar.gz` | HiveOS custom miner |

## Quick start

Ready-to-edit launch scripts are included for the main coins (`miner-<coin>.sh` for Linux/macOS,
`miner-<coin>.bat` for Windows), and for the Epic Cash duals `miner-epic-xmr` and `miner-epic-scash`. Open one, put in your wallet, run it — or start the miner by hand:

```
cpuminer-rplant -a <algo> -o <port> -u <WALLET>.<worker>
```

For example, Monero:

```
cpuminer-rplant -a rx/0 -o 7080 -u <XMR_WALLET>.rig1
```

## Pool URL (`-o`)

Several short forms are accepted. A **bare port** uses the geo picker, which connects to the nearest working
stratum region:

```
-o <port>                              # geo — nearest region, plain
-o <port> --tls                        # geo — nearest region, TLS
-o eu.rplant.xyz:<port>                # fixed region, plain
-o eu.rplant.xyz:<port> --tls          # fixed region, TLS
-o stratum+tcp://eu.rplant.xyz:<port>  # explicit, plain
-o stratum+tcps://eu.rplant.xyz:<port> # explicit, TLS
```

Regions: `eu` (France), `asia` (Singapore), `na` (Canada). `--noauto` keeps the host you gave.

## Several pools and dual mining

Each `-a` starts a pool section; the `-o -u -p` after it belong to that algorithm. Several `-o` in one section
are backups of each other:

```
cpuminer-rplant -a rx/0 -o 7080 -u <XMR_WALLET> -o eu.rplant.xyz:7080 -u <XMR_WALLET>
```

**Epic Cash dual.** Epic mines RandomX only on part of its blocks. When the first section is `rx/epic`, every
following section with another algorithm is the dual coin: the CPU mines Epic on its RandomX heights and the dual
coin on the rest, without a restart:

```
cpuminer-rplant -a rx/epic -o 7050 -u <EPIC_ADDRESS> -a rx/0 -o 7080 -u <XMR_WALLET>
```

Without a second section the miner simply waits through the heights that are not RandomX.

## Threads and power

- `-t N` — exactly **N** threads; `-t -N` — **N** fewer than the plan (keeps the machine responsive).
- omitted — automatic: the miner plans threads per L3 cache domain for the chosen algorithm.
- `--calibrate` — measures the best thread count for `-a` on this machine and prints the command line to use
  (including `--cpu-affinity` when pinning helps), then exits.
- `--eco=N` — accept up to **N**% lower hashrate for fewer threads (less power, less heat).
- `--half` — mine on half of the machine, leave the other half to other work.
- `--fullpower` — a little more hashrate; the machine becomes unresponsive while mining.
- `--cpu-affinity=MASK` — pin threads to specific CPUs. Advanced: take the mask `--calibrate` prints rather than
  writing one by hand.
- `--bench=N[m]` — offline benchmark for **N** seconds (minutes with `m`), no pool needed.

## Monitoring (`--api-json`)

```
cpuminer-rplant -a rx/0 -o 7080 -u <WALLET> --api-json 127.0.0.1:4048
```

- `GET /summary` — hashrate, shares, threads and the miner's version and build.
- `POST /control` — `{"action":"pause"|"resume"|"shutdown"}`. Off unless `--api-control` is given, and authorized
  by `--api-token=SECRET` as a bearer token.

## Supported coins

The pool's coins this miner mines (`-o` = the pool port):

| Coin | Algo (`-a`) | Port (`-o`) |
|---|---|---|
| Adventurecoin (ADVC) | `yespoweradvc` | 7149 |
| Avian (AVN) | `minotaurx` | 7068 |
| Babacoin (BBC) | `ghostrider` | 7082 |
| BlockZero (BLOZ) | `rx/blockzero` | 7170 |
| C64Chain (C64) | `rx/wow` | 7162 |
| Cascoin (CAS) | `minotaurx` | 7018 |
| ConnectCoin (CONN) | `rx/2b` | 7194 |
| Epic Cash (EPIC) | `rx/epic` (dual, see above) | 7050 |
| Jetsam (JTM) | `towerwalk` | 7191 |
| Korsh (KSH) | `yespowerksh` | 7196 |
| Lumenite (LMT) | `homescrypt` | 7186 |
| LuckyPepe (LPEPE) | `yescryptr32` | 7047 |
| MicroBitcoin (MBC) | `power2b` | 7022 |
| Miners World Coin (MWC) | `yespowermwc` | 7046 |
| Monero (XMR) | `rx/0` | 7080 |
| NexCoin (NXC) | `yespowersugar` | 7042 |
| NULL (NULL) | `nullpow` | 7073 |
| Numen (NUMN) | `poscan` | 7189 |
| Obidoge (OBD) | `minotaurx` | 7063 |
| Opacra (OPCA) | `rx/opca` | 7087 |
| Privacy Bank Chain (PBC) | `rx/pbc` | 7183 |
| Privacy Data Coin (PDC) | `rx/arq` | 7193 |
| Raptoreum (RTM) | `ghostrider` | 7056 |
| Ratatoskr (RATR) | `yespower` | 7122 |
| Rhino (RMC) | `yespowerr16` | 7161 |
| Salvium (SAL) | `rx/0` | 7130 |
| SatoshiCash (SCASH) | `rx/scash` | 7019 |
| Tidecoin (TDC) | `yespowertide` | 7059 |
| Yenten (YTN) | `yespowerr16` | 3382 |
| Zecnero (ZMR) | `rx/zecnero2` | 7135 |
| Zephyr (ZEPH) | `rx/0` | 7100 |
| Zycord (ZCD) | `rx/2` | 7197 |

The other algorithms in `--help` are for coins mined elsewhere or not on the pool yet.

## Options

```
Usage: cpuminer-rplant [OPTIONS]

  -a, --algo=ALGO           specify the algorithm to use
                              rx/0           Monero (XMR)
                              rx/2           Zycord (ZCD)
                              rx/wow         C64Chain (C64)
                              rx/blockzero   BlockZero (BZR)
                              rx/byze        Byze (BYZ)
                              rx/scash       SatoshiCash (SCASH)
                              rx/2b          Kadikama (KAD), ConnectCoin (CONN)
                              rx/hobc        HobbyHash (HOBC) V6 RandomX
                              randomzqvx     Zerqavon (ZQVX)
                              rx/pbc         Privacy Bank Chain (PBC)
                              rx/vrl         Virel (VRL)
                              rx/zecnero2    Zecnero (ZMR)
                              rx/opca        Opacra (OPCA)
                              rx/grox        Grox (GROX)
                              rx/epic        Epic Cash (EPIC)
                              rx/gnr         Genoryn (GNR)
                              rx/arq         Privacy Data Coin (PDC)
                              ghostrider     Raptoreum (RTM)
                              neuromorph     Cereblix (CRB)
                              towerwalk      Jetsam (JTM)
                              homescrypt     Lumenite (LMT)
                              mercahash      Mercatura (MCA)
                              poscan         Numen (NUMN)
                              isochron       Plaine (PLNE)
                              verushash      Verus (VRSC), Nerbus (NRB)
                              nullpow        NULL (NULL)
                              yespowertide   Tidecoin (TDC)
                              yespower       Ratatoskr (RATR)
                              yespoweradvc   Adventurecoin (ADVC)
                              yespowermwc    Miners World Coin (MWC)
                              yespowerr16    Yenten (YTN)
                              power2b        MicroBitcoin (MBC)
                              minotaurx      Avian (AVN)
                              yespowerurx    UraniumX (URX)
                              yespowersugar  Sugarchain (SUGAR)
                              yespoweriots   IOTS
                              yespower-b2b   generic yespower + blake2b
                              civiclight     CivicNet (CIVC)
                              yespowerksh    Korsh (KSH)
                              yescrypt       Globalboost-Y (BSTY)
                              yescryptr8     BitZeny (ZNY)
                              yescryptr16    GoldCash (GOLD)
                              yescryptr32    LuckyPepe (LPEPE)
  -o, --url=URL             URL of mining server
  -u, --user=USERNAME       username for mining server
  -p, --pass=PASSWORD       password for mining server

  -b, --api-bind=ADDR:PORT  raw text API (legacy)
      --api-json=ADDR:PORT  JSON API over HTTP: GET /summary, POST /control
      --api-control         allow POST /control (pause, resume, shutdown)
      --api-token=SECRET    bearer token required by POST /control
      --bench=N[m]          run offline benchmark for N seconds (N minutes with m)
      --calibrate           measure the optimal thread count and exit
      --eco=N               accept up to N% lower hashrate for fewer threads (less power)
  -c, --config=FILE         load a JSON-format configuration file
      --cpu-affinity=MASK   pin threads to specific CPUs (advanced; --calibrate prints the mask)
      --fullpower           slightly higher hashrate, but the machine becomes unresponsive
      --half                mine on half the machine, leave the other half to the server
      --cpu-priority=N      set process priority (0 idle, 2 normal to 5 highest)
  -D, --debug               enable debug output
  -h, --help                display this help and exit
  -k, --keepalive           send keepalive to prevent timeout
  -l, --log-file=FILE       log all output to a file
      --msr=on|off          enable or disable the MSR mod for maximum hashrate (default: on)
      --noauto              disable geo stratum pick (use the given host only)
      --save                save the resulting config to file (autosave is off by default)
  -S, --rsyslog=HOST[:PORT] send log to a remote syslog server over UDP (default port 514)
      --reset-on-stale[=N]  reconnect after N stale shares in a row (default 3)
      --no-color            disable colored output
  -K, --param-key=KEY       key (pers) parameter for algos that use it
  -N, --param-n=N           N parameter for yespower/yescrypt algos
  -R, --param-r=N           R parameter for yespower/yescrypt algos
  -P, --protocol-dump       verbose dump of protocol-level activities
  -x, --proxy=URL           SOCKS5/HTTP proxy: [socks5://|http://][user[:pass]@]host:port
  -r, --retries=N           number of times to retry before switch to backup server (default: 5)
      --retry-pause=N       time to pause between retries, in seconds (default: 5)
  -t, --threads=N           CPU threads (default: auto; negative = that many fewer than
                            the calibrated plan, or than all threads where there is none)
      --time-limit=N        maximum time [s] to mine before exiting the program
      --tls                 enable SSL/TLS support
      --user-agent=UA       set a custom user-agent string for the pool
  -V, --version             output version information and exit
```

## Notes

- For the best RandomX and heavy-algorithm hashrate run as root / Administrator: the miner then applies the MSR
  mod (on by default, `--msr=off` to skip) and reserves huge pages.
- Windows: the archive carries the WinRing0 driver the MSR mod needs; some antivirus tools flag it. Without it
  the miner still works, only RandomX is slower.
- HiveOS: add a custom miner with the `cpuminer_rplant-<version>hive.tar.gz` URL; the algorithm, pool and wallet
  come from the flight sheet as usual.
