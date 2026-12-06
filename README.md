# CProt Virtual

**Turnkey Software Protection for Windows `x64` (`EXE` / `DLL`) & `.NET`**

CProt Virtual protects desktop applications, libraries, and commercial software against cracking, tampering, and reverse-engineering — without slowing down runtime performance and with zero hardware (HWID) lock.

---

### What We Do

- **Core Logic Virtualization** — isolates sensitive routines inside a custom protected runtime environment
- **Anti-Debug & Memory Shield** — blocks live debugging, inspection, and unauthorized memory dumping
- **String & Resource Encryption** — protects internal strings, paths, and metadata
- **Turnkey Delivery via Telegram** — our team configures the protection profile for your binary and delivers a standalone protected build

### Supported Formats

- **Native Windows:** PE32+ (`x86-64` `.exe` / `.dll`)
- **.NET:** Managed assemblies (`.exe` / `.dll`)
- **Output:** Standalone protected file with zero external runtime dependencies

---

### Public Repositories

- **SDK & Integration Headers:** [cprot-sdk](https://github.com/cprot-ae/cprot-sdk) — lightweight C/C++ markers and .NET attributes (`CPROT_VM_BEGIN`, `[CProtVirtualize]`)
- **Auto-SDK Analyzer:** [cprot-auto-sdk](https://github.com/cprot-ae/cprot-auto-sdk) — scans C/C++ and C#/.NET projects and automatically wires `cprot-sdk` markers into critical functions
- **Binary Diff & Inspector:** [cprot-verify](https://github.com/cprot-ae/cprot-verify) — inspects Windows `EXE` / `DLL` files and compares Original vs Protected builds (sections, entropy, strings, PDB)

### Links

- **Website:** [cprot.ae](https://cprot.ae/)
- **Store:** [cprot.ae/product.php](https://cprot.ae/product.php)
- **Documentation:** [cprot.ae/docs.php](https://cprot.ae/docs.php)
