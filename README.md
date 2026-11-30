<h1 align="center">🤖 Automated Chatbot Test Suite</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
  <img src="https://img.shields.io/badge/Allure-Reports-orange?style=flat-square" />
</p>

> End-to-end UI test automation framework for an HR chatbot web platform, built with Selenium, PyTest and Allure.

## 📖 Overview

A modular test framework covering the chatbot platform's main modules: analytics & reports, chatbots, settings, user management, central repository and unhandled chats. Every test is logged, screenshotted on failure, and reported through **Allure**.

## 📂 Structure

```
Chatbot_automation_script/
├── analytics_module/      # analytics & reports tests
├── chat_bots_module/      # bot creation / config tests
├── setting_module/        # settings tests
├── user_management/       # user CRUD tests
├── central_repository/    # repository tests
├── unhandled_chats/       # unhandled-chat tests
├── com_hrbot_constant/    # locators & constants
├── com_hrbot_drivers/     # WebDriver setup
├── com_hrbot_logger/      # logging
├── com_hrbot_reports/     # report output
├── com_htbot_utility/     # shared helpers
└── com_screen_shots/      # failure screenshots
```

## 🚀 Run

```bash
pip install selenium pytest allure-pytest
cd Chatbot_automation_script
pytest --alluredir=allure-results
allure serve allure-results
```

## 👤 Author

**Mudasir Syed** · [GitHub](https://github.com/Syedmudasar)
