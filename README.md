# 🌐 Boli Check

### Offline JSON Translation Validator

Boli Check is a lightweight, browser-based translation
validation tool designed for developers, translators,
localization teams and open-source maintainers.

It helps identify common translation errors before
software releases.

## 🚀 Live Demo

[Launch Boli Check](https://himanshu1034.github.io/boli-check/)

## ✨ Features

- Missing translation key detection
- Empty translation detection
- Extra key detection
- Placeholder mismatch detection
- Nested JSON support
- Unicode and multilingual support
- Downloadable JSON validation reports
- Offline functionality
- Zero external dependencies
- No API key required
- Mobile responsive interface

## 🎯 Why Boli Check?

Maintaining multilingual applications can be difficult.

A missing translation or incorrect placeholder can
cause unexpected application behaviour.

Boli Check simplifies translation validation through
a lightweight browser-based interface.

## 🛠 Technology Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Application structure |
| CSS3 | Responsive interface |
| JavaScript | Validation engine |
| JSON | Translation data |
| GitHub Pages | Web hosting |

## 📖 How to Use

1. Open Boli Check.
2. Upload or paste your source JSON.
3. Upload or paste your translated JSON.
4. Click Run Validation.
5. Review detected issues.
6. Export the validation report.

## 🔍 Example

Source JSON

    {
      "welcome": "Hello {{name}}",
      "login": "Login"
    }

Translation JSON

    {
      "welcome": "नमस्ते {{user}}",
      "login": ""
    }

Expected validation results

- Placeholder mismatch detected
- Empty translation detected

## 🔒 Privacy

All validation happens locally inside your browser.

- No external API calls
- No account registration required
- No translation files uploaded to a server

## 📦 Local Installation

Clone the repository

    git clone https://github.com/HIMANSHU1034/boli-check.git

Open index.html in your browser.

No package installation is required.

## ⚠️ Limitations

- Supports JSON objects with string values.
- Arrays and numeric values are unsupported.
- Does not evaluate translation meaning or grammar.
- Advanced ICU message syntax is not supported.

## 🗺 Roadmap

- [x] JSON translation validation
- [x] Placeholder detection
- [x] JSON report export
- [ ] Command-line interface
- [ ] GitHub Actions integration
- [ ] Automated regression tests
- [ ] YAML translation support
- [ ] CSV translation support
- [ ] Multiple language comparison
- [ ] Advanced ICU message validation

## 🤝 Contributing

Contributions, bug reports and feature suggestions
are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your improvements.
4. Test your changes.
5. Submit a pull request.

## 🐛 Report Issues

[Create an Issue](https://github.com/HIMANSHU1034/boli-check/issues)

Please include a minimal reproducible example
without confidential information.

## 👨‍💻 Author

**Himanshu Pal**

GitHub: [HIMANSHU1034](https://github.com/HIMANSHU1034)

Developed with AI assistance.

## ⭐ Support

If you find Boli Check useful, consider starring
the repository and sharing your feedback.

---

Built with ❤️ by Himanshu Pal
