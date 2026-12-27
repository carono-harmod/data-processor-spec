# Data Processor

Version 0.1.0 (draft). Normative terms follow BCP 14 and the Harmod Specification Standard.

PROCESS-001: The process operation MUST accept an opaque value, perform the provider's explicitly documented processing behavior, and return the resulting value or an explicit typed error. Input and output representation are independent of the provider's implementation language and application domain.

PROCESS-002: A provider MUST document the supported input values, observable behavior, output properties, limits and failure semantics in its own implementation specification. A value outside its declared support MUST fail explicitly with UNSUPPORTED_DATA; it MUST NOT silently transform or invent data. This generic contract does not prescribe a specific calculation, model, workflow, request format or response format.

PROCESS-003: Publishing or enabling a processor does not imply data routing. A composition explicitly chooses a compatible provider and passes values through declared contracts. Additional processing stages are independent modules or explicitly enabled extensions, not mandatory hooks in this base contract. No dependencies on user input, transport, models, storage or output UI are imposed.

Conformance uses a declared fixture processor, its supported inputs, deterministic observable results, explicit rejection of unsupported data and provider replacement without modifying the consumer. No real model or executable implementation is included here.
