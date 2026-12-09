> [!NOTE]
> **Legacy source repository.** The maintained report now lives in the consolidated [LetsDefend portfolio — Linux Memory Forensics](https://github.com/sudoroot-ux/LetsDefend/tree/main/labs/incident-response-and-dfir/linux-memory-forensics). Original files and Git history are retained here for provenance.

# Linux Memory Forensics

> **Portfolio consolidation:** The maintained technical analysis is now available in the [Blue Team Portfolio](https://github.com/sudoroot-ux/blue-team-portfolio/tree/main/dfir/linux-memory-forensics). This repository preserves the original illustrated report and its history.

**Independent LetsDefend learning portfolio · Kadir Oruç**

Linux volatile evidence analysis. This repository documents an authorised training exercise, not a production incident or professional engagement.

[Read the original technical report (PDF)](./LetsDefend_Linux_Memory_Forensics_Writeup.pdf)

## Executive summary

The report covers kernel identification, process and socket enumeration, PID/PPID correlation, open files and shell history.

## Scope and evidence

- Evidence source: forensic.lime screenshots; Volatility 3 Framework 2.7.0.
- Original report: linked above; preserved unchanged.

## Investigation approach

Record image identity and hash where available; identify kernel and symbols; compare process, socket and file artefacts; distinguish observed results from potential interpretations.

## Defensive interpretation

Memory evidence is point-in-time and may be incomplete; corroborate findings with persistent host logs and disk artefacts.

## Limitations and confidence

Original image unavailable; fourteen visible lesson questions and fourteen unique quiz questions; related challenge not investigated.

The PDF is the primary record for screenshot references and detailed reasoning. This overview does not introduce new lab results or assert independent reproduction.

## Further reading

- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — incident response context.
- [MITRE ATT&CK](https://attack.mitre.org/) — behaviour-based mapping when supported by evidence.

## Responsible publication

Training material only. Do not use lab indicators as production blocklists or interpret suggested actions as completed remediation. Consult the platform's disclosure rules before redistributing lab solutions.
