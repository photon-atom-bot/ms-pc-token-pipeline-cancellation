# Cancelamento do pipeline de tokens

Dedicated Microsoft PC Management validator consumer. This repository invokes exactly one validation from the upstream reusable suite; it does not duplicate the source implementation.

- **Validator ID:** `token-pipeline-cancellation`
- **Purpose:** Verificar que o pipeline respeita cancelamento já solicitado antes de gerar tokens.
- **What it checks:** Com CancellationToken cancelado antes da enumeração, exige OperationCanceledException.
- **Suite:** [pinned upstream reusable workflow](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/.github/workflows/microsoft-pc-management-validation-suite.yml)
- **Pinned source revision:** `797d19f43d102209b4a4409535e5d1bc229c5aec`

## Upstream implementation

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm/Generation/TokenGenerationPipeline.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm/Generation/TokenGenerationPipeline.cs)

## Test evidence

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/tests/OpenClaw.LLM.Tests/TokenGenerationPipelineTests.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/tests/OpenClaw.LLM.Tests/TokenGenerationPipelineTests.cs)

## Invocation

On push to `main`, pull requests to `main`, or manual dispatch, `.github/workflows/validate-upstream.yml` calls the upstream suite with `validator_id: token-pipeline-cancellation` and the pinned SHA above. Update both pins together when intentionally upgrading the suite/source revision.

The upstream validator command is:

```text
cd Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith && dotnet test tests/OpenClaw.LLM.Tests/OpenClaw.Llm.Tests.csproj --filter 'FullyQualifiedName~HonorsCancellation'
```

## Limitations

- Não testa cancelamento durante chamada de backend lenta.
- A suíte LLM não compila neste SHA por declaração de classe C# inválida em InferenceTests.cs.

This consumer reports upstream validation results; it does not patch or conceal failures in the source repository.
