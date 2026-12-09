# Meltdown and Spectre — Experiment Report

**Name:** Mohammad Sameer · **Student ID:** 2447529

**Summary:** I ran the Meltdown and Spectre proof-of-concept attacks inside an Ubuntu virtual machine (VirtualBox) on an x86-64 machine, booted with `mitigations=off` so the operating-system defences were disabled. The outcome follows the usual pattern: **Spectre is exposed, while Meltdown is stopped by the CPU itself.** The Spectre program ran, but the timing signal it relies on was too noisy inside a VM to reveal the secret. The Meltdown cross-privilege read returned only garbage.

A formatted PDF version of this report is in [`report.pdf`](report.pdf) (LaTeX source: `report.tex`).

## 1. How the attacks work

Both attacks abuse features that make CPUs fast: out-of-order execution, speculative execution and caches. A CPU may start running instructions before it knows they are needed. When it guessed wrong, it throws away the registers and memory results, but the **cache keeps traces** of what the wrong-path instructions touched. The attacker then reads those traces.

### Shared technique: Flush+Reload

1. The attacker prepares a probe array and flushes it from the cache (`clflush`).
2. During speculation, the secret byte is used as an index into the array, so exactly one entry is loaded into the cache.
3. The attacker times a read of every entry (`rdtsc`). The one fast entry shows the secret value.

`rdtsc` and `clflush` are x86 instructions, so these demos target x86 CPUs.

### Meltdown (CVE-2017-5754)

Meltdown lets an unprivileged program read kernel memory. The program attempts a read of a forbidden kernel address. That raises a fault, but out-of-order execution has already started the next instructions, which use the forbidden value to index the probe array. The fault is handled and the result discarded, yet the cache entry remains and Flush+Reload recovers the byte. Repeated over many addresses, this can dump kernel or physical memory. It mainly affected Intel CPUs and is fixed in newer hardware and by Kernel Page-Table Isolation (KPTI).

### Spectre (CVE-2017-5753, CVE-2017-5715)

Spectre makes a program leak its **own** memory through branch prediction.

- **Variant 1, bounds check bypass (CVE-2017-5753):** the predictor is trained to expect that an array-bounds check passes. An out-of-bounds index is then supplied, and the CPU speculatively reads beyond the array and leaves the value in the cache before the check fails.
- **Variant 2, branch target injection (CVE-2017-5715):** the predictor is poisoned so an indirect jump speculatively lands on an attacker-chosen gadget that leaks data.

Spectre affects almost all modern CPUs (Intel, AMD, ARM) and is harder to remove, since branch prediction is central to performance.

### What to expect here

Meltdown crosses the user/kernel boundary and is closed in recent hardware, so it should fail. Spectre stays inside one process and is only partly mitigated, so it is the one that should still work.

## 2. Experiment setup and experiences

| Item | Value |
| --- | --- |
| Hypervisor | VirtualBox |
| Guest OS | Ubuntu Linux (x86-64) |
| Boot flags | `mitigations=off` (added in GRUB, then `update-grub` and reboot) |

### What I did

1. **Checker.** Ran `spectre-meltdown-checker`. It listed Spectre v1 and v2 as vulnerable (KO) and Meltdown as OK (Figure 1).
2. **Spectre.** Built and ran `crozone/SpectrePoC`. It executed, but every byte came back "Unclear" with scores around 995–999 for both the best and second-best guess (Figure 2).
3. **Meltdown.** Cloned and built `IAIK/meltdown` with `make`; everything compiled (Figure 3). I then ran the cross-privilege test, where `secret` stores a known message at a physical address and `physical_reader` tries to read it as an unprivileged process. Only garbage came back (Figure 4).

### The main problem

The Spectre attack depends on very precise cache timing. VirtualBox virtualises the timer and the cache behaviour, which adds noise, so nearly every probe looked like a cache hit and the real secret byte could not be separated from the noise. Getting a clean Spectre result would most likely need Ubuntu installed on bare metal (dual boot or a live USB) rather than in a VM.

### Does it work at the end?

Partly, and as the hardware predicts. The checker confirmed Spectre exposure and Meltdown protection. The Spectre program ran but could not recover the secret in the VM. The Meltdown read was blocked.

## 3. Results

### Figure 1 — Checker output

Summary line with `mitigations=off`:

- **CVE-2017-5753 (Spectre v1): KO**
- **CVE-2017-5715 (Spectre v2): KO**
- **CVE-2017-5754 (Meltdown): OK**

Other KO entries: CVE-2018-3639, CVE-2023-23583, CVE-2024-36350, CVE-2024-45332. Inconclusive (??): CVE-2022-40982, CVE-2024-28956. All others were OK.

![spectre-meltdown-checker summary](checker.png)

### Figure 2 — Spectre proof of concept

![SpectrePoC: every byte Unclear, score about 999](spectre.png)

### Figure 3 — Meltdown builds on x86

![IAIK/meltdown build](meltdown-build.png)

### Figure 4 — Meltdown blocked

![physical_reader output: garbage](meltdown-blocked.png)

**In short:** with OS mitigations off, Spectre is reported vulnerable and its PoC runs but is defeated by VM timing noise, while the Meltdown read of protected memory is blocked by the CPU.

## 4. How the attacks can be fixed

### Software

- **KPTI** hides most kernel memory from user-mode page tables, stopping Meltdown at some performance cost.
- **Retpoline** rewrites indirect branches so the CPU cannot speculate through them (Spectre v2).
- **Bounds-check hardening** adds `lfence` or index masking after array checks (Spectre v1).
- **Predictor controls** (IBRS, IBPB, STIBP) and predictor flushing on context switches stop one process from training another's predictions.
- **Microcode updates** add those controls and allow the OS to disable Speculative Store Bypass (CVE-2018-3639) via `prctl`/`seccomp`.

These cost performance, which is why `mitigations=off` exists: fine for demonstrations like this one, unsafe in production.

### Hardware

- **Meltdown fix in silicon:** newer CPUs (roughly late 2018 onward) check permissions before a speculative result can be forwarded.
- **Predictor isolation:** newer designs separate or tag predictor state per context and add enhanced IBRS.
- **Limit:** Spectre v1 abuses correct, useful speculation, so it cannot be fully removed without losing performance. Sensitive code must still be protected in software.

## References

1. Spectre & Meltdown checker — https://github.com/speed47/spectre-meltdown-checker
2. IAIK Meltdown PoC — https://github.com/IAIK/meltdown
3. crozone SpectrePoC — https://github.com/crozone/SpectrePoC
4. M. Lipp et al., *Meltdown: Reading Kernel Memory from User Space*, USENIX Security 2018.
5. P. Kocher et al., *Spectre Attacks: Exploiting Speculative Execution*, IEEE S&P 2019.
