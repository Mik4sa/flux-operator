# Vendored fluxcd/pkg modules (TEST BRANCH ONLY)

This directory contains copies of the `github.com/fluxcd/pkg/runtime` and
`github.com/fluxcd/pkg/apis/event` modules from the branch
`event-metadata-cel` of https://github.com/Mik4sa/fluxcd-pkg
(fluxcd/pkg commit 3a999db0 + "Add custom event metadata from object via CEL annotation").

They are wired in via `replace` directives in `go.mod`, so that a flux-operator
image can be built for testing fluxcd/flux2#5946 (custom event metadata from
object via the `event.toolkit.fluxcd.io/metadata` CEL annotation) before the
change is released upstream.

Do NOT include this directory in a pull request.
