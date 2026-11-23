# On-device machine learning

Tantal develops three Rust components for running models locally. The
keyboard already uses D3 in experimental builds, and the NPU research
tools use npusvc.

## npusvc

npusvc loads LiteRT and runs TFLite models on a CPU, GPU or NPU. The
caller selects the hardware and provides the runtime and plugin paths.
Tantal uses it to test model execution on Pixel devices, including the
Tensor accelerator on the Pixel 10 Pro.

## npusvc SDK

The SDK provides Rust APIs for building model graphs, loading weights
and running models through LiteRT on Linux x86-64 and Android arm64.
Both npusvc and D3 use it. An Android service client is planned alongside
the system service.

## D3

D3 turns key taps and preceding text into word suggestions, picks a word
for auto-correction and predicts the next word. It runs on the device.
The [Tantal keyboard](/apps/keyboard) can use D3 in builds that include
its models. The same decoder also runs from a command-line tool for
research and for exporting keyboard assets.

## Planned system service

The system service is intended to provide offline speech recognition,
transcription, translation and text-to-speech. The design calls for a
service without network access and for apps to request permission to
use it. The system service and its app API have yet to ship.
