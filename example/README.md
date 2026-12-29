# Reachability Analysis Example

Two small Go programs use the same vulnerable library, at the same version. An ordinary scanner treats them the same. Reachability analysis does not.

Back to [Awesome Reachability Analysis Tools](../README.md)

**Tested on 29 December 2026** with govulncheck 1.11.0 and Go 1.27.5, using a local copy of three Go vulnerability records for `golang.org/x/text`. Results against the live database can differ as records are added.

## The two programs

Both depend on `golang.org/x/text` 0.3.6, which has two known vulnerabilities in its `language` package:

- [GO-2021-0113](https://pkg.go.dev/vuln/GO-2021-0113), CVE-2021-38561, fixed in 0.3.7
- [GO-2022-1059](https://pkg.go.dev/vuln/GO-2022-1059), CVE-2022-32149, fixed in 0.3.8

| Program | What it does |
|---|---|
| [`calls-it`](calls-it/main.go) | Calls `language.Parse`, a function affected by GO-2021-0113 |
| [`imports-it`](imports-it/main.go) | Imports the same package but calls no affected function |

## The result

| Program | Package in use | Known vulnerabilities in it | Reachable |
|---|---|---|---|
| `calls-it` | Yes | 2 | **1** |
| `imports-it` | Yes | 2 | **0** |

For `calls-it`, govulncheck names the exact line:

```text
Vulnerability #1: GO-2021-0113
    Out-of-bounds read in golang.org/x/text/language
    Found in: golang.org/x/text@v0.3.6
    Fixed in: golang.org/x/text@v0.3.7
    Example traces found:
      #1: main.go:10:26: app.main calls language.Parse
```

For `imports-it` it reports: `Your code is affected by 0 vulnerabilities.`

## It works on the compiled program too

```bash
govulncheck -mode binary ./calls-it
```

This found the same vulnerability without the source, by reading the symbols in the binary. There is a catch: it can only show that the function is present, not the path that leads to it. Stripped binaries give it less to work with.

## Run it yourself

```bash
go install golang.org/x/vuln/cmd/govulncheck@latest

cd calls-it
go mod init example.com/calls-it
go get golang.org/x/text@v0.3.6
govulncheck ./...
```

Do the same in `imports-it`.

## What to take from this

- **Fix `calls-it` first.** Its code calls the affected function. If the language tag came from a user, an attacker could trigger the bug.
- **Do not forget `imports-it`.** One new line of code could make it reachable. Upgrade it in the normal cycle.
- **Record the decision.** For `imports-it`, a VEX statement with the justification "vulnerable code not in execute path" explains why a scanner's alert does not apply.
