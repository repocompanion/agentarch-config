# Verify a Repo Companion change

Use this checklist before you push a change to `repocompanion/companion`.

1. Read `AGENTS.md`, `CONTRIBUTING.md`, and `SECURITY.md` before changing
   anything. Read the code you are changing and match the surrounding style.
2. Run `make verify` from the repository root and fix every failure. It checks
   `gofmt` on `cmd` and `internal`, runs `go vet ./...`, runs `go test ./...`,
   and runs `go build ./...`.
3. If the change affects behavior, add a regression test for a bug fix or
   tests for new behavior. Update `README.md`, `docs/`, or command help when
   behavior or setup changes.
4. Re-read the diff before pushing. Confirm it contains no tokens, credentials,
   private repository content, personal data, internal planning notes, scratch
   files, or changes under `.github/workflows`.
5. Use a conventional commit subject. Push the branch and open the pull request
   with what changed and how you verified it.
6. Keep the pull request's checks green. Never push to `main` directly.
