# Incident Response Playbook — Ransomware / Third-Party Supply Chain Attack

A written incident response playbook mapped to the NIST SP 800-61 lifecycle (Detect → Contain → Eradicate → Recover → Report), built around a scenario where a banking organization is compromised through a third-party supply chain attack. The playbook also includes a tabletop exercise that introduces an unexpected complication to stress-test the plan and find where it needed to be revised.

## Why this project

I wanted a project that tested judgment — what it's actually like to make decisions under pressure during an attack, minimize the damage, protect the systems, eradicate the threat, and figure out how to prevent it from happening again. My other projects (AWS quarantine, Splunk detection lab, Docker/Kali recon lab) are more about detection and infrastructure. This one is about decision-making instead.

## Structure

1. **Scenario Overview** — attack vector
2. **Detect** — detection sources and scope assessment
3. **Contain** — mitigating the attack
4. **Eradicate** — malware/persistence removal and verification
5. **Recover** — restoration once criteria are met
6. **Report** — internal, regulatory, and post-incident reporting, including relevant compliance timelines
7. **Tabletop Exercise** — a twist (partially compromised backups) run against the plan above, including where it broke and what changed as a result
8. **Lessons Learned**

## Key decision points

- **Containment targets the host, not the file.** Isolating an already-encrypted file doesn't do much — the bigger risk is the attack spreading to other systems on the network. Isolating the host is what actually stops that.
- **Evidence gets preserved before any cleanup starts.** Documenting everything early matters for later analysis, for knowing what to watch for going forward, for employee training, and for any legal follow-up — all of which gets lost if cleanup happens first.
- **"Once it's safe" isn't a real recovery gate.** Recovery needs actual, well-defined criteria to check against — no corrupted files, no data loss, systems verified back to standard — not just a general feeling that things are fine.
- **The tabletop exercise found a real gap.** It revealed that the playbook, as originally written, didn't account for the backups themselves being compromised. Following the plan as-is in that scenario would have caused a bigger problem than it solved — which is exactly what the exercise was for.

## Framework reference

[NIST SP 800-61 Rev. 2 — Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final)

## Author

Mohid Khalid — [LinkedIn](https://www.linkedin.com/in/mohid-khalid-010ab4326/)
