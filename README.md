# nofilter-nfexec

BOF pair for WFP-based SYSTEM token acquisition and command execution.

## Acknowledgement

Based on the NoFilter research by **Ron Ben Yizhak** (Deep Instinct), presented at DEF CON 31.
Original research: https://www.deepinstinct.com/blog/nofilter-abusing-windows-filtering-platform-for-privilege-escalation

## BOFs

- **nofilter** - acquires a SYSTEM token via the Windows Filtering Platform
- **nfexec** - executes commands in the SYSTEM context obtained by nofilter

## Build

```
make all
```

## Usage

```
COFFLoader64.exe go bin/nofilter.x64.o
COFFLoader64.exe go bin/nfexec.x64.o <command>

cli4bofs exec bin/nofilter.x64.o
cli4bofs exec bin/nfexec.x64.o str:<command>

inline-execute nofilter.x64.o
inline-execute nfexec.x64.o <command>
```

## Disclaimer

This tool is provided for authorized red-team engagements and security research only. Unauthorized use against systems you do not own or have explicit written permission to test is prohibited. The author assumes no responsibility for misuse or damage caused by this software.

## License

MIT, see [LICENSE](LICENSE).
