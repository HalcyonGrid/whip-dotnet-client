# The WHIP .NET client has moved into the Halcyon repository

The WHIP client is now developed inside the Halcyon repository (GitHub
`HalcyonGrid/halcyon`), next to Chattel, which uses it, decided in Halcyon's ADR 0026.
It is still a separate NuGet package, `Halcyon.Whip.Client` 2.0.0 (Apache-2.0), the 2018
rename of `InWorldz.Whip.Client`, published from there by a tag (`whip-client/v2.0.0`;
see `docs/chattel/releasing.md` in Halcyon). Do not develop it here any more; this
repository should be archived.

Where it is now (Halcyon, branch `modernize/dotnet11` until that is merged):

| Here | In Halcyon |
| --- | --- |
| `Source/whip-dotnet-client/` (formerly `client/`), `README.md`, `LICENSE` | `InWorldz/Halcyon.Whip.Client/` |
| `docs/` and its decision records | `docs/whip-client/`, `docs/whip-client/adr/` (cited as `ADR whip-client/NNNN`) |

**History.** Branch `master` (22 commits, including the decision-record backfill that
was not yet pushed) was imported with `git filter-repo` (paths rewritten, so
`git log --follow` works) in Halcyon's merge commit `d391040a` ("Import the WHIP .NET
client with its history"). There the library became an SDK-style project for .NET 10
and .NET 11. Apart from the namespace rename, its only behaviour change since the
published 1.1.0 is the 10-second socket send and receive timeouts already on `master`;
Chattel's frozen WHIP frame tests and its real-WHIP-server test pass with it.

**Not imported:**

- `whipclone`, `whipstress` and `analyzer/analyzer.py`: .NET Framework utilities and a
  script that nothing uses and that do not build on current .NET. They are in the
  imported history if they are ever needed.
- The solution and AppVeyor configuration, replaced by Halcyon's build and workflows.
- Branch `standardizing` (merged as pull request #1) and branch
  `plan/modernize-whip-client` (no commits beyond `master`).
- Tags.
