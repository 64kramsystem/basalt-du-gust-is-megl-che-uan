Basalt fork that simulates Basalt's `peer` and `split` layouts on one discrete GPU for testing and benchmarking.
Use `--diag-gpu-simulate MIB,MIB,...` with `--gpu 0 --gpu-mode peer` or `--gpu-mode split`. Each logical card gets its own
VRAM budget and exchanges data through pinned host RAM over the same physical PCIe link. [Supported models and usage](docs/configuration/diagnostics.md#dumps-and-speculation-tests).
