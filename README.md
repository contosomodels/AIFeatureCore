# Contoso.AI.AIFeatureCore

A lightweight .NET library for managing AI feature state and readiness detection.

## Installation

Install via NuGet Package Manager:

```bash
dotnet add package Contoso.AI.AIFeatureCore
```

Or via Package Manager Console:

```powershell
Install-Package Contoso.AI.AIFeatureCore
```

## Features

- **AI Feature State Management**: Track the readiness state of AI features with `AIFeatureReadyState` enum
- **Result Handling**: Robust result handling with `AIFeatureReadyResult` and `AIFeatureReadyResultState`
- **Exception Management**: Built-in support for extended error information

## Usage

### Basic Example

```csharp
using Contoso.AI;

// Check if an AI feature is ready
AIFeatureReadyState state = AIFeatureReadyState.Initializing;

// Handle the result of an AI feature operation
AIFeatureReadyResult result = AIFeatureReadyResult.Success();

// Handle failure with exception details
try
{
    // Your AI feature logic
}
catch (Exception ex)
{
    AIFeatureReadyResult failedResult = AIFeatureReadyResult.Failed(ex);
    Console.WriteLine($"AI Feature failed: {failedResult.ExtendedError?.Message}");
}
```

### AI Feature States

The library provides three states for tracking AI feature readiness:

- `NotReady` - Feature is not yet ready for use
- `Ready` - Feature is initialized and ready to use
- `Initializing` - Feature is currently being initialized

## Requirements

- .NET 8.0 or later
- Windows 10.0.19041.0 or later

## License

This project is licensed under the MIT License.

## Support

For issues, questions, or contributions, please open an issue in the repository.
