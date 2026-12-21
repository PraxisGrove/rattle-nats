# `rattle-nats`

Sans-I/O CNCF **NATS & JetStream** wire protocol (`INFO`, `CONNECT`, `PUB`, `HPUB`, `SUB`, `UNSUB`, `MSG`, `HMSG`, `PING`, `PONG`, `+OK`, `-ERR`, and `NATS/1.0` headers) and `*`/`>` hierarchical wildcard `NatsSubjectRouter` written in 100% pure Rattle.

## Features

- **Streaming NATS & JetStream Framer**: Incremental `\r\n` control-line & `<#bytes>` binary payload parser/encoder supporting `NATS/1.0` status headers (`503 No Responders`, `408Timeout`) and `HPUB`/`HMSG` header blocks.
- **Subject Validation & Wildcard Routing**: Strict dot-delimited subject validation plus single-token (`*`) and multi-token tail (`>`) `NatsSubjectRouter`.

## License

Apache-2.0
