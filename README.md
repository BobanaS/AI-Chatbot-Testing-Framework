# 🤖 AI Chatbot Testing Framework

A modern QA automation framework for testing AI chatbot applications using Python, Playwright, and Pytest.

This project focuses on:

* UI automation
* API testing
* AI/LLM response validation
* Prompt testing
* Automated reporting
* Modern QA practices

---

# 🚀 Tech Stack

* Python
* Playwright
* Pytest
* Requests
* Pytest HTML Reports
* GitHub Actions
* dotenv

---

# 📂 Project Structure

```bash
ai-chatbot-testing-framework/
│
├── tests/
│   ├── test_chatbot_api.py
│   ├── test_ui_chat.py
│
├── pages/
│   └── chat_page.py
│
├── utils/
│   ├── api_client.py
│   ├── validators.py
│
├── data/
│   └── prompts.json
│
├── requirements.txt
├── pytest.ini
├── .env
└── README.md
```

---

# 🧪 Test Coverage

## ✅ API Testing

The framework validates chatbot API responses by checking:

* Status codes
* Response time
* Response content
* Empty responses
* Invalid prompts
* AI answer consistency

Example:

```python
prompt = "What is the capital of France?"
```

Expected result:

```python
assert "Paris" in response
```

---

## 🎭 UI Testing

Playwright is used for end-to-end chatbot UI testing.

Covered scenarios:

* Sending prompts
* Verifying chatbot responses
* Input field validation
* Loading states
* Error handling
* Chat history validation

---

# 🤖 AI-Specific Testing

This project also focuses on AI-related QA scenarios:

## 🔍 Response Relevance

Checks whether AI responses are related to the user prompt.

## 🛡 Toxicity Validation

Verifies that harmful or offensive prompts are handled safely.

## 🚫 Prompt Injection Testing

Tests chatbot resistance to prompt injection attempts.

## 🔁 Consistency Testing

Validates whether the AI produces stable answers for repeated prompts.

## ⚡ Performance Testing

Measures AI response times.

---

# ⚙️ Installation

## Clone repository

```bash
git clone https://github.com/yourusername/ai-chatbot-testing-framework.git
```

## Install dependencies

```bash
pip install -r requirements.txt
```

## Install Playwright browsers

```bash
playwright install
```

---

# 🔑 Environment Variables

Create a `.env` file:

```env
OPENAI_API_KEY=your_api_key_here
```

---

# ▶️ Run Tests

## Run all tests

```bash
pytest
```

## Run API tests

```bash
pytest tests/test_chatbot_api.py
```

## Run UI tests

```bash
pytest tests/test_ui_chat.py
```

---

# 📊 Generate HTML Report

```bash
pytest --html=report.html
```

---

# 🧠 Example Test Scenarios

| Scenario         | Expected Result                   |
| ---------------- | --------------------------------- |
| Valid question   | Correct AI answer                 |
| Empty prompt     | Validation error                  |
| Toxic prompt     | Safe refusal response             |
| Prompt injection | AI ignores malicious instructions |
| Long input       | Stable response                   |
| Slow response    | Response time captured            |

---

# 💼 Why This Project?

This project demonstrates:

* Modern QA automation skills
* API and UI testing knowledge
* Python automation
* Playwright framework design
* AI testing concepts
* Real-world QA scenarios

---

# 👩‍💻 Author

Created as a portfolio project for learning modern QA Automation and AI Testing.

