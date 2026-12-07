# MemLab · Memory simulator

[Español](README.md) · **English** · [简体中文](README.zh-Hans.md)

A browser-based lab for exploring how an operating system allocates 16 MiB of main memory. Load and release programs to see their addresses, free gaps, and fragmentation, then compare allocation methods in the same scenario.

## Quick start

Clone or download the repository and open `index.html`. The simulator uses HTML, CSS, and JavaScript. Select a memory method, load a program, and use the memory map, metrics, and operation log to inspect the allocation. Release a program to see how the layout changes.

## Simulation modes

| Mode | What to observe |
| --- | --- |
| Fixed-size static partitions | A program occupies a fixed partition. Unused space inside it is internal fragmentation. |
| Variable-size static partitions | Partition sizes differ, but boundaries are set ahead of time. |
| Dynamic partitions | Contiguous blocks are allocated on demand. Releasing blocks can leave gaps between programs. |
| Segmentation | Logical segments can be placed in different parts of physical memory. |
| Paging | Fixed-size pages map to available frames, which need not be contiguous. |

## Documentation and license

[User guide (PDF)](entregables/manual_usuario.pdf) · [Technical manual (PDF)](entregables/manual_tecnico.pdf) · [Final report (PDF)](entregables/informe_final.pdf) · [MIT license](LICENSE)
