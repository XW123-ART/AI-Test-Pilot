# Test Helper

A comprehensive testing assistant for Python projects, providing tools for test automation, data generation, and test reporting.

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
from test_helper import TestHelper

# Initialize the helper
helper = TestHelper()

# Use the various modules
helper.locator_ai.find_element("button", "Submit")
helper.data_gen.generate_user_data()
helper.reporter.generate_report()
```

## Documentation

Check out the [documentation](docs/) for more detailed information.

## Contributing

Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on how to contribute to this project.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
