# Local AI workflows

Nioni Studio runs ComfyUI workflows on your own machine through a managed engine. Your model files stay in folders you control, and your personal ComfyUI installation stays independent.

## Run a workflow from an editor

1. Open Photo, Video, or Audio from Home.
2. Select a workflow from the **Workflow Library**.
3. In the editor’s **Generate** panel, supply the inputs the workflow needs, such as a prompt, an image, or a reference clip. Set the options the workflow exposes.
4. Generate and continue editing. In Photo, generated images and inpainted results come back to the active document as editable, undoable layers.

The models and components required depend on the workflow. Available GPU memory can affect which model settings are practical.

## Customize a workflow

Use the **Node Editor** to inspect or change the underlying graph. Use the **Workflow Builder** to choose which controls appear in an editor’s Generate panel. A reusable workflow can expose the inputs you adjust regularly while keeping the full graph available for deeper changes.

[Product guide](GUIDE.md) · [Build and release status](BUILD.md) · [Project home](../README.md)
