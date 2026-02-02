# Couper IntelliJ Plugin

IntelliJ IDEA plugin for [Couper](https://couper.io) API Gateway configuration files.

## Features

- **Syntax Highlighting** - HCL syntax with Couper-specific semantics
- **Code Completion** - Context-aware suggestions for blocks, attributes, and functions
- **Validation** - Real-time error detection against Couper schema
- **Documentation** - Hover tooltips and quick documentation (Ctrl+Q)
- **Navigation** - Go to Definition (Ctrl+Click) for labels and references
- **Find Usages** - Track where backends, access controls are used

## Architecture

This plugin depends on the official [JetBrains HCL/Terraform plugin](https://github.com/JetBrains/intellij-plugins/tree/master/terraform) (`org.intellij.plugins.hcl`) for HCL parsing infrastructure. Couper-specific features (completion, validation, documentation) are driven by `schema.json`, the same schema used by the [VS Code extension](https://github.com/coupergateway/couper-vscode).

## Requirements

- IntelliJ IDEA 2025.1 or later (Community or Ultimate)
- Also works with: GoLand, PyCharm, WebStorm, and other JetBrains IDEs

## Installation

### From JetBrains Marketplace

1. Open Settings/Preferences → Plugins → Marketplace
2. Search for "Couper"
3. Click Install

### Manual Installation

1. Download the latest release from [GitHub Releases](https://github.com/coupergateway/couper-intellij/releases)
2. Open Settings/Preferences → Plugins → ⚙️ → Install Plugin from Disk
3. Select the downloaded ZIP file

## Development

```bash
# Build the plugin
./gradlew buildPlugin

# Run in sandbox IDE
./gradlew runIde

# Run tests
./gradlew test
```

## Related Projects

- [couper](https://github.com/coupergateway/couper) - Couper API Gateway
- [couper-vscode](https://github.com/coupergateway/couper-vscode) - VS Code extension
- [couper-examples](https://github.com/coupergateway/couper-examples) - Example configurations

## License

MIT
