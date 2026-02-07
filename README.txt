README

---

# Playwright Setup Guide (VS Code)

This guide explains how to install Playwright using **Visual Studio Code** and run sample tests successfully.

---

## 1. Install Required Components

Install the following prerequisites:

### a. Node.js (Run JavaScript Everywhere)

* Download and install from:
  [https://nodejs.org/en](https://nodejs.org/en)
* Recommended version: **Node.js 18+**

### b. Visual Studio Code

* Download and install from:
  [https://code.visualstudio.com](https://code.visualstudio.com)

---

## 2. Create a New Project

1. Open **Visual Studio Code**
2. Create a new folder named **Demo Project**
3. Open the folder in VS Code

---

## 3. Verify Node.js Installation

1. Open a **New Terminal** in VS Code
2. Run the following command:

```bash
node -v
```

If Node.js is installed correctly, the version number will be displayed.

---

## 4. Install Playwright VS Code Extension

1. Open **Extensions** in VS Code
2. Search for **Playwright Test for VS Code**
3. Install the extension

This enables:

* Running tests from the editor
* Debugging tests
* Viewing traces and reports

---

## 5. Install Playwright Framework

1. Open the **Demo Project** folder
2. Open a **New Terminal**
3. Run the following command:

```bash
npm init playwright@latest
```

### ⚠️ Windows Execution Policy Issue (if applicable)

If you encounter an execution policy error, run this command **once**:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Close the terminal, open a new one, and run the Playwright init command again.

---

## 6. Initialize the Project

During initialization, answer the prompt questions:

* Choose **JavaScript** or **TypeScript**
* Accept default test folder (`tests`)
* Install browsers (choose **Yes**)
* Add GitHub Actions (optional)

This creates:

* `playwright.config.js`
* Sample test files
* Required browser binaries

---

## 7. Configure Playwright

Open **playwright.config.js** to configure:

* Reporters (HTML, list, etc.)
* CI/CD settings
* Browser selection
* Environment-specific options

Example:

```js
use: {
  trace: 'on-first-retry',
}
```

---

## 8. Run Sample Test

1. Open **Test Explorer** in VS Code
2. Run the generated sample test
   **OR** use the terminal:

```bash
npx playwright test
```

View the HTML report:

```bash
npx playwright show-report
```

---

## ✅ You’re Ready

You now have:

* Playwright installed
* VS Code integration enabled
* Sample tests running locally

---

