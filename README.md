# Awesome Reachability Analysis Tools

Reachability analysis tools work out whether vulnerable code in a dependency can actually run in your application or device. Scanners report every known vulnerability in every component. Reachability narrows that list to the ones your code can hit, so you know what to fix first.

> **Who maintains this:** Isaac ([@webbedgem](https://github.com/webbedgem)), who works in marketing at [Finite State](https://finitestate.io), a vendor of commercial product security software. Finite State sells a product in this space, so its links are marked † and held to the same [inclusion rules](CONTRIBUTING.md) as everyone else's. Competitors are listed. Corrections and additions are welcome by pull request.

## Contents

- [See it work](#see-it-work)
- [Levels of reachability](#levels-of-reachability)
- [What reachability cannot tell you](#what-reachability-cannot-tell-you)
- [Open source reachability analysis tools](#open-source-reachability-analysis-tools)
- [Build your own: call graphs and code analysis](#build-your-own-call-graphs-and-code-analysis)
- [Binary and firmware reachability](#binary-and-firmware-reachability)
- [Runtime evidence](#runtime-evidence)
- [Record the result: VEX](#record-the-result-vex)
- [Other prioritization signals](#other-prioritization-signals)
- [Commercial reachability platforms](#commercial-reachability-platforms)
- [FAQ](#faq)

## See it work

Two programs, one vulnerable library. Both would trigger the same alert in an ordinary scanner.

| Program | Known vulnerabilities in the package | Reachable |
|---|---|---|
| Calls the affected function | 2 | **1** |
| Only imports the package | 2 | **0** |

The [example](example/README.md) has the code, the commands and the full output.

## Levels of reachability

Vendors use the word for very different things. Ask which level a tool works at.

| Level | Question it answers | Strength of evidence |
|---|---|---|
| Component present | Is the package in the product? | Weak. This is ordinary SCA |
| Component loaded | Is the package imported, linked or loaded? | Better |
| Function reachable | Is there a call path from your code to the vulnerable function? | Strong |
| Data reachable | Can attacker-controlled input get to that function? | Stronger |
| Observed at runtime | Did the code run while we watched? | Strong if seen, inconclusive if not |

## What reachability cannot tell you

- **"Not reachable" is not proof of safety.** Reflection, dynamic loading, function pointers and plugins can hide call paths.
- **It needs function-level data.** Many advisories do not name the vulnerable function, so someone has to work it out from the patch.
- **It goes stale.** A new release or configuration can make unreachable code reachable, so re-run it for every build.

## Open source reachability analysis tools

- [govulncheck](https://github.com/golang/vuln) - The Go team's scanner. Reports the vulnerabilities your code calls, using a curated database.
- [OSV-Scanner](https://github.com/google/osv-scanner) - Offers call analysis to check whether a vulnerable function is used.
- [dep-scan](https://github.com/owasp-dep-scan/dep-scan) - OWASP scanner that shows which known vulnerabilities your code reaches.
- [Dependabot reachability](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-reachability-analysis-for-dependabot-alerts) - How GitHub applies reachability to its own alerts. A GitHub feature, not open source.
- [Eclipse Steady](https://github.com/eclipse-steady/steady) - Combines static and dynamic analysis for Java. *(no commits in 2+ years)*

## Build your own: call graphs and code analysis

- [atom](https://github.com/AppThreat/atom) - Resolves calls and data flows into a graph, and supplies reachability evidence to cdxgen and dep-scan.
- [Joern](https://github.com/joernio/joern) - Code property graphs you can query, across source, bytecode and binaries.
- [CodeQL](https://github.com/github/codeql) - Query libraries for data-flow and call-graph analysis. Check the license terms for private code.
- [WALA](https://github.com/wala/WALA) - Static analysis libraries for Java bytecode and JavaScript.
- [SootUp](https://github.com/soot-oss/SootUp) - Modern rewrite of the Soot framework for Java.
- [OPAL](https://github.com/opalj/opal) - Extensible Java bytecode analysis in Scala.
- [PyCG](https://github.com/vitsalis/PyCG) - Static call graphs for Python.
- [Infer](https://github.com/facebook/infer) - Interprocedural static analyzer for Java, C++, Objective-C and C.
- [code2flow](https://github.com/scottrogowski/code2flow) - Approximate call graphs for Python, JavaScript, Ruby and PHP. *(no commits in 2+ years)*

## Binary and firmware reachability

Firmware often arrives without source, so analysis works on call paths recovered from compiled code.

- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) - Cross-references and call trees from disassembled code.
- [angr](https://github.com/angr/angr) - Control-flow graph recovery and symbolic execution.
- [radare2](https://github.com/radareorg/radare2) - Scriptable cross-reference and graph analysis.
- [cwe_checker](https://github.com/fkie-cad/cwe_checker) - Static checks on binaries, useful alongside a call-path review.

## Runtime evidence

- [Kubescape](https://github.com/kubescape/kubescape) - Kubernetes security platform with eBPF-based runtime monitoring.
- [Kubescape node-agent](https://github.com/kubescape/node-agent) - The agent that observes workloads on each node.

## Record the result: VEX

A reachability finding is only useful to customers if you can hand it over. The VEX justification "vulnerable code not in execute path" exists for this case.

- [OpenVEX specification](https://github.com/openvex/spec) - Minimal VEX format.
- [vexctl](https://github.com/openvex/vexctl) - Create and apply OpenVEX documents.
- [go-vex](https://github.com/openvex/go-vex) - Go library for VEX.
- [CSAF](https://github.com/oasis-tcs/csaf) - Advisory standard with a VEX profile.

## Other prioritization signals

Reachability asks "can it happen here?" These ask "is it happening anywhere?"

- [CISA KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - Vulnerabilities known to be exploited.
- [EPSS](https://www.first.org/epss/) - Estimated probability that a vulnerability will be exploited in the next 30 days.
- [SSVC](https://github.com/CERTCC/SSVC) - Decision trees for choosing how quickly to act.
- [CISA Vulnrichment](https://github.com/cisagov/vulnrichment) - CVE records enriched with SSVC and other data.
- [Reachability and CRA triage](https://finitestate.io/blog/reachability-analysis-cra-vulnerability-prioritization) † - Using reachability in EU Cyber Resilience Act vulnerability handling.

## Commercial reachability platforms

Listed alphabetically. Methods differ widely, so check languages covered and which [level](#levels-of-reachability) each one supports.

| Platform | Focus |
|---|---|
| [Aikido](https://www.aikido.dev) | Reachability within a combined application security platform |
| [Endor Labs](https://www.endorlabs.com) | Function-level reachability for open source dependencies |
| [Finite State](https://finitestate.io/use-cases/reachability-driven-vulnerability-prioritization) † | Reachability and exploitability context for connected products and firmware |
| [Semgrep](https://semgrep.dev) | Reachability in its supply chain product |
| [Snyk](https://snyk.io) | Reachability within its SCA product |
| [Socket](https://socket.dev) | Dependency security with reachability analysis |

## FAQ

**What is the difference between reachable and exploitable?**
Reachable means the vulnerable code can run. Exploitable means an attacker can also trigger it usefully in your setup. Every exploitable issue is reachable, but not the reverse.

**Is static or runtime reachability better?**
They fail differently. Static analysis can flag paths that never run. Runtime observation misses paths that did not run during the test. Using both gives the best evidence.

**Can I ignore unreachable vulnerabilities?**
You can put them lower in the queue. Record the reason, set a review date and re-check on each release.

## More lists

- [Awesome CRA Compliance Tools](https://github.com/webbedgem/awesome-cra-compliance-tools) - Tools, checklist and templates for the EU Cyber Resilience Act.
- [Awesome SBOM Tools](https://github.com/webbedgem/awesome-sbom-tools) - Generate, check, merge and monitor SBOMs.
- [Awesome Firmware Security and Analysis Tools](https://github.com/webbedgem/awesome-firmware-security-tools) - Unpack, analyze, emulate and harden firmware.

## Contributing

Read the [contribution rules](CONTRIBUTING.md), then open a pull request.

## License

Released under [CC0 1.0](LICENSE). GitHub links and project activity last checked on 29 December 2026.
