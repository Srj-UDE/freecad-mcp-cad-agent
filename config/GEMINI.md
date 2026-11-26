# Workspace & Tool-Calling Guardrails
- Never execute PowerShell or shell commands for file searches or status narration.
- Scope all file operations strictly to the active CAD project directory.
- Always invoke `freecad` MCP tools directly for 3D geometry creation, inspection, and validation.
- Verify `Shape.isValid()` and report bounding box / volume metrics after every solid operation.