# quic-go-utls

Fork of `github.com/quic-go/quic-go` that uses `github.com/bogdanfinn/utls` for the handshake, so QUIC and HTTP/3
connections can carry a browser fingerprint. Used by `github.com/bogdanfinn/tls-client` for HTTP/3. Module
`github.com/bogdanfinn/quic-go-utls`, default branch `master`, tags `vX.Y.Z-utls`.

Depends on `utls` and `fhttp`. For local work, uncomment the `replace` directives at the bottom of `go.mod`;
comment them out again before a release.

## Layout

- Root: QUIC transport, connection, streams. utls is wired in through `internal/handshake/crypto_setup.go`,
  `internal/qtls/`, `client.go` and `transport.go`.
- `http3/`: HTTP/3 client and server (settings, header order)

## Rules

- Keep the diff against upstream minimal and in upstream style.
- Linting: `.golangci.yml`; GitHub workflows are inherited from upstream.
- Commands: `go build ./... && go vet ./...`, tests per package with `go test ./<pkg> -run <Test>`.
