# Contributing to Customer Segmentation Project

First off, thank you for considering contributing to this project! 🎉

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)

## Code of Conduct

This project adheres to a code of conduct that all contributors are expected to follow. Please be respectful and constructive in all interactions.

## How Can I Contribute?

### 🐛 Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When creating a bug report, include:

- Clear, descriptive title
- Steps to reproduce the issue
- Expected vs. actual behavior
- Environment details (Python version, OS, etc.)
- Code snippets or error messages

### 💡 Suggesting Enhancements

Enhancement suggestions are welcome! Please include:

- Clear description of the feature
- Why this enhancement would be useful
- Possible implementation approach
- Any relevant examples or mockups

### 🔧 Code Contributions

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes**
4. **Test thoroughly**
5. **Commit with clear messages**: `git commit -m 'Add amazing feature'`
6. **Push to your fork**: `git push origin feature/amazing-feature`
7. **Open a Pull Request**

## Development Setup

```bash
# Clone your fork
git clone https://github.com/yourusername/customer-segmentation.git
cd customer-segmentation

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install development dependencies (if any)
pip install pytest black flake8
```

## Coding Standards

### Python Style Guide

- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) style guide
- Use meaningful variable names
- Add docstrings to functions and classes
- Keep functions focused and concise
- Maximum line length: 100 characters

### Documentation

- Update README.md if adding new features
- Add inline comments for complex logic
- Include docstrings with parameter descriptions
- Update requirements.txt if adding dependencies

### Testing

- Test your changes before submitting
- Ensure the notebook runs from start to finish
- Verify all visualizations render correctly
- Check that CSV exports are generated properly

## Commit Guidelines

### Commit Message Format

```
<type>: <subject>

<body>

<footer>
```

### Types
- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Code style changes (formatting, etc.)
- **refactor**: Code refactoring
- **test**: Adding or updating tests
- **chore**: Maintenance tasks

### Examples

```
feat: Add DBSCAN clustering algorithm

Implemented DBSCAN as an alternative to K-Means for
customers who want density-based clustering.

Closes #42
```

```
fix: Resolve silhouette score calculation error

Fixed issue where silhouette scores were calculated
incorrectly for K=2. Updated the scoring logic to
handle edge cases properly.
```

## Pull Request Process

1. **Update Documentation**: Ensure README and other docs reflect your changes
2. **Test Thoroughly**: Run the entire notebook and verify outputs
3. **Clear Description**: Explain what your PR does and why
4. **Link Issues**: Reference any related issues
5. **Request Review**: Tag maintainers for review
6. **Address Feedback**: Respond to review comments promptly

### PR Checklist

- [ ] Code follows the project's style guidelines
- [ ] Self-review of code completed
- [ ] Comments added to complex sections
- [ ] Documentation updated
- [ ] No new warnings generated
- [ ] All cells execute successfully
- [ ] Outputs are as expected

## Contribution Ideas

Looking for where to start? Here are some ideas:

### Easy (Good First Issues)
- Improve code comments and documentation
- Fix typos in README or notebook
- Add more visualization examples
- Enhance error handling

### Medium
- Add support for CSV data import
- Implement additional clustering algorithms
- Create interactive Plotly visualizations
- Add data validation functions

### Advanced
- Build Streamlit dashboard
- Implement automated testing suite
- Add time-series segmentation tracking
- Create REST API for predictions
- Add Docker containerization

## Questions?

Feel free to:
- Open an issue with your question
- Reach out to maintainers
- Check existing documentation

## Recognition

All contributors will be recognized in the project README. We appreciate your time and effort! 🙏

---

**Happy Contributing!** 🚀
