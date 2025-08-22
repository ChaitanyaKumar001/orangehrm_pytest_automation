# OrangeHRM Pytest Automation

Pytest-based automation framework for testing **OrangeHRM** login functionality with **HTML report generation**.

---

## Features

- Page Object Model (POM) design
- Pytest-based test execution
- Selenium WebDriver for browser automation
- HTML reports generated automatically

---

## Project Structure
├── conftest.py             # Pytest fixtures and setup
├── selenium_helper.py      # Helper functions for Selenium
├── login_page.py           # Page Object for Login page
├── test_login_feature_1.py # Test cases for login
├── test_login_feature_2.py # Additional login tests
├── Hrm_reports/            # Generated HTML reports (ignored in git)
├── requirements.txt        # Python dependencies
└── docs/
    └── report.png         # Generated report(screenshot)


--- 

## Installation
Clone the repo
```bash
git clone https://github.com/ChaitanyaKumar001/orangehrm_pytest_automation.git
cd orangehrm_pytest_automation
```
Install dependencies
```bash
pip install -r requirements.txt
```
--- 

## Sample Report
Here’s an example of the generated HTML test report:
![Test Report Screenshot](docs/sample_report.png)

---

## Usage
Run the tests with:
```bash
pytest --html=report.html
```

---

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.


