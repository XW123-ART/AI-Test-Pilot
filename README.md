# AI Test Pilot

AI-powered testing assistant for solving real testing pain points, providing tools for test automation, data generation, and test reporting.

## Features

- **Locator AI**: Smart element locator for UI testing
- **Detective**: Test case analyzer and optimizer
- **Data Gen**: Test data generator with various strategies
- **Reporter**: Comprehensive test reporting tools
- **CLI**: Command-line interface for easy usage

## Installation

```bash
pip install -e .
```

## Usage

```python
from ai_test_pilot import AITestPilot

# Initialize the pilot
pilot = AITestPilot()

# Use the various modules
pilot.locator_ai.find_element("button", "Submit")
pilot.data_gen.generate_user_data()
pilot.reporter.generate_report()
```

## Documentation

Check out the [documentation](docs/) for more detailed information.

## Contributing

Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on how to contribute to this project.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
