# KernID (`kernid-sec`)

Zero-IP EU Cyber Resilience Act (Regulation (EU) 2024/2847) and Machinery Regulation (EU 2023/1230) software compliance tooling for embedded hardware manufacturers. Source code and unstripped `.elf`/`.map` build artifacts stay inside your local build host.

## Public Repositories

| Repository | Purpose | Status |
| :--- | :--- | :--- |
| [`kernid-sec/dwarf-vex-benchmark`](https://github.com/kernid-sec/dwarf-vex-benchmark) | MIT-licensed 24-case ARMv7-M DWARF/.map reachability VEX benchmark (Clang, GNU `arm-none-eabi-gcc`, Keil/IAR maps, signed Ed25519 overrides) | [![Benchmark CI](https://github.com/kernid-sec/dwarf-vex-benchmark/actions/workflows/benchmark.yml/badge.svg)](https://github.com/kernid-sec/dwarf-vex-benchmark/actions/workflows/benchmark.yml) |
| [`kernid-sec/homebrew-tap`](https://github.com/kernid-sec/homebrew-tap) | Official Homebrew tap for the free offline `kernid` CLI (`brew install kernid-sec/tap/kernid`) | Active |
| [`kernid-sec/scoop-bucket`](https://github.com/kernid-sec/scoop-bucket) | Official Windows Scoop bucket for the `kernid` CLI | Active |

## Links

- **Benchmark Hub:** [English](https://kernid.com/en/benchmark/) | [Türkçe](https://kernid.com/benchmark/) | [Deutsch](https://kernid.com/de/benchmark/)
- **Free Offline CLI:** https://kernid.com/en/cli/
- **VulnDB (EUVD / KEV / EOL):** https://kernid.com/en/vulndb/
- **Security & CVD (RFC 9116):** https://kernid.com/.well-known/security.txt
