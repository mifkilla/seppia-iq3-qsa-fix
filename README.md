# Seppia IQ3 - QSA long-context fix

An experimental downstream fork of [timoncool/seppia](https://github.com/timoncool/seppia), itself a fork of [Sfumato AI Seppia](https://github.com/sfumato-ai/seppia). The goal is to retain timoncool's IQ1-IQ3 expert support while backporting an upstream fix for a long-context GPU race.

## What changed

- Base: timoncool/seppia `a24f3951b48bfc418233e78616c1cb8b9385c7e1` (release `v0.5.0-tc.1`).
- Backport: upstream [PR #94](https://github.com/sfumato-ai/seppia/pull/94), commit `1bcdfc12a0850e061e79d2a10079567f9538d2d3`, by Zhanliang Liu and upstream contributors. The patch adds synchronization before the QSA radix selection routines modify shared metadata and includes regression cases for prefill-shaped inputs.
- Purpose: reduce the risk of out-of-bounds CUDA access or incorrect selection caused by that specific shared-memory race. A similar failure can have other causes; this fix is not a guarantee of system stability or model accuracy.

The original project README is preserved as [README.upstream.md](README.upstream.md). See it for the original architecture, supported formats, build options, requirements and acknowledgements. This fork is independently maintained and is not an official Sfumato AI or timoncool release.

## Build

Use the upstream build instructions and prerequisites in [README.upstream.md](README.upstream.md). For example, with a working CMake, Ninja, CUDA toolkit and C++20 compiler, the `sm89` preset targets an RTX 4090:

```powershell
cmake --preset sm89
cmake --build --preset sm89 --parallel 2
```

The Windows build tested for this fork used CUDA 12.8, MSVC 14.44 and the Windows 10 SDK. It used a separately prepared portable compiler environment; the commands above describe the upstream preset, not a fully reproducible environment recipe. No prebuilt binaries, proprietary weights, personal configuration files or benchmark prompts are included.

## Validation and limitations

The following are observations on one Windows system with an RTX 4090, not independent benchmark guarantees:

- The QSA kernel regression executable passed once, then passed five additional consecutive runs, including the backported prefill cases.
- A Cyber IQ3 model with a separate DFlash2 drafter and a configured 262,144-token context passed a 250,093-input-token retrieval request, followed by three approximately 240K-input requests. Ten additional approximately 243K-input domain probes completed without a CUDA error; nine met the automated checks. The remaining probe gave an incorrect arithmetic result.
- On a separate set of 40 short requests, the automated quality score was 99.375/100. The median reported decode rate was approximately 516 tokens/s across 46 engine requests producing at least 32 tokens. This is a narrow workload, not end-to-end throughput: processing a 250K-token input took approximately 23 seconds before generation. Quality checks are heuristic and model-dependent.
- Tests used one request at a time and resource monitoring. Long-running operation, other hardware, other models, vision, concurrent serving, and all failure modes have not been comprehensively verified.

The original fault occurred on a long request after a prior 250K request. The backported test and subsequent successful sequence make the upstream race a plausible explanation; they do not prove that it was the sole cause.

## Updating

Track both upstream projects. Before incorporating newer releases, verify whether the QSA fix and IQ1-IQ3 support are present, retain attribution and license notices, build a separate candidate, and repeat kernel and long-context regression tests before replacing a working deployment. See upstream PR #94 and issue [#92](https://github.com/sfumato-ai/seppia/issues/92) for context.

## License

This fork retains the upstream [Business Source License 1.1](LICENSE), including its Additional Use Grant and Change Date. It is not Apache-2.0 today; the license describes the later Change License. See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) for bundled components. Model weights and draft models are separate works with their own licenses.