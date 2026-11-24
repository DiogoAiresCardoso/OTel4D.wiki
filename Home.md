OTel4D sends traces, logs, and metrics from Delphi applications to an OpenTelemetry Collector or compatible receiver using binary OTLP/HTTP. It propagates W3C Trace Context and offers optional FireDAC instrumentation. The verified target is Delphi 10.2 Tokyo Win32.

## Start here

- [Integrate a Delphi application](https://github.com/DiogoAiresCardoso/OTel4D/wiki/Delphi-integration). Build the package, run a local trace, configure Bearer authentication, and propagate context.
- [Use logs, metrics, and FireDAC](https://github.com/DiogoAiresCardoso/OTel4D/wiki/Logs-metrics-and-FireDAC). Record structured logs and metrics or migrate existing database components.
- [Operate and verify delivery](https://github.com/DiogoAiresCardoso/OTel4D/wiki/Delivery-and-verification). Interpret acknowledgements, retries, drops, flush, and shutdown.

## Understand and contribute

- [Implementation and decisions](https://github.com/DiogoAiresCardoso/OTel4D/wiki/Implementation-and-decisions). Follow configuration, capture, aggregation, encoding, and transport.
- [Source and verification map](https://github.com/DiogoAiresCardoso/OTel4D/wiki/Source-and-verification-map). Find the Pascal units, examples, and tests for each behavior.
- [Translate OpenTelemetry examples to Delphi](https://github.com/DiogoAiresCardoso/OTel4D/wiki/Languages-to-Delphi). Map the official language examples to OTel4D.
- [OpenTelemetry specifications and compatibility](https://github.com/DiogoAiresCardoso/OTel4D/wiki/OpenTelemetry-references). Follow the official source repositories, transport specification, and semantic conventions.
- [Implementation milestones](https://github.com/DiogoAiresCardoso/OTel4D/wiki/Implementation-milestones). Read the development sequence for logs, metrics, and FireDAC.

This wiki documents the independent OTel4D library. The matching [versioned documentation](https://github.com/DiogoAiresCardoso/OTel4D/tree/f88a0f15a4ecf33e07403753f271aba030eba69e/docs) and [README](https://github.com/DiogoAiresCardoso/OTel4D/blob/f88a0f15a4ecf33e07403753f271aba030eba69e/README.md) are in the source repository. The project is distributed under the [Apache License 2.0](https://github.com/DiogoAiresCardoso/OTel4D/blob/f88a0f15a4ecf33e07403753f271aba030eba69e/LICENSE). [Notices](https://github.com/DiogoAiresCardoso/OTel4D/blob/f88a0f15a4ecf33e07403753f271aba030eba69e/NOTICE)
