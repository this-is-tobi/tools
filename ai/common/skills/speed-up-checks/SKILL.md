---
name: speed-up-checks
description: Find what makes a test suite, a local gate or a CI pipeline slow, and shorten it without checking less. Use when tests or CI take too long, when asked to make them faster or cheaper, or when a slow step is noticed while doing something else.
---

# Speed Up Checks

A check gets faster by not doing the same work twice, never by checking less. Measure, shorten the longest part, measure again, stop when the next part is not worth its change.

## 1. Measure

**A pipeline takes as long as its longest chain of jobs.** Shortening a job outside that chain changes nothing for whoever waits. Look at several runs: one run says little about a shared runner.

```sh
# The four longest jobs of the last successful runs of a workflow
for id in $(gh run list --workflow ci.yml --status success --limit 5 --json databaseId --jq '.[].databaseId'); do
  gh api "repos/{owner}/{repo}/actions/runs/$id/jobs?per_page=100" --jq '[.jobs[] | select(.conclusion == "success") | {s: ((.completed_at | fromdate) - (.started_at | fromdate)), name, id}] | sort_by(-.s) | .[:4][] | "\(.s)s\t\(.id)\t\(.name)"'; echo
done

# The steps of one of them, by its id
gh api "repos/{owner}/{repo}/actions/jobs/<id>" --jq '.steps[] | select(.completed_at) | "\((.completed_at | fromdate) - (.started_at | fromdate))s\t\(.name)"' | sort -rn
```

Then the tests inside it, slowest first:

```sh
# Go, by test
go test -json -count=1 ./... > t.json
jq -rs '[.[] | select(.Action == "pass" and .Test and (.Test | contains("/") | not))] | sort_by(-.Elapsed) | .[:15][] | "\(.Elapsed)s\t\(.Package)\t\(.Test)"' t.json

# Vitest, by file
vitest run --reporter=json --outputFile=t.json
jq -r '[.testResults[] | {s: ((.endTime - .startTime) / 1000), name}] | sort_by(-.s) | .[:15][] | "\(.s)s\t\(.name)"' t.json

# pytest, by test
pytest --durations=15
```

A flat list means that no test is the problem: profile the whole suite (`go test -cpuprofile`, `node --cpu-prof`, `py-spy`) and look for what every test pays for.

## 2. Name the cause before changing anything

| What it looks like | What to do |
| ------------------ | ---------- |
| The code asks the same question again and again (files, links, a remote) | Ask once and hand the answer on. This one makes the product faster too, so look for it first |
| Each test builds the same expensive thing (a key, a hash, a database, a compiled program) | Build it once for the suite when tests only read it; use the cheapest valid parameters when they do not |
| A test sleeps, or waits for a timeout | Wait for the event, or give the code a clock that the test moves |
| One package or file is most of the time, and runs serially | Cut its tests in parts and run the parts at the same time |
| One job is much longer than all the others | Cut it in two by a rule that stays even when files are added |
| Jobs run that the change cannot affect | Filter by path, and keep one job that always reports the status |
| The same build happens in several jobs | Cache it, or build once and pass it on as an artifact |
| Compiling costs more than testing | Compile the test program once and run it in parts |

## 3. Prove that nothing is lost

- The same tests run before and after: compare the names, not only the count. Parts must add up to the whole, and a new file must land in a part by itself.
- Break one rule that the fast test covers and see it fail.
- A result kept from an earlier run is keyed by the content of everything it depends on. When that is unknown, run it.
- Compare times on the same machine and say how many runs the number comes from.
- Never skip a test, raise a retry count or loosen a bound to win time. A faster runner comes last: it hides the cause and is paid on every run.

## 4. Spend less while working

- Print failures only, keep the full output in a file and say where it is.
- Run the parts that do not depend on each other at the same time, and the long ones in the background.
- While working, check what the change can reach. Check everything once before pushing, then let CI be the check.
- A script written a second time belongs in the repository's own tooling, with a line on when to use it.

Finish with the numbers before and after, what caused the wait, and what was left as it is.
