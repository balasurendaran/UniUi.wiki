Welcome to the UniUi wiki!

# 📦 How to Use `uni-ui-form-builder` in Your Application

This guide explains how to install and use the `uni-ui-form-builder` npm package in your own React project.

---

## 1. Install the Package

```sh
npm install uni-ui-form-builder
# or
yarn add uni-ui-form-builder
```

---

## 2. Install Peer Dependencies

Make sure your project also has these dependencies (if not, install them):

```sh
npm install react react-dom antd react-hook-form
```

---

## 3. Import and Use Components

You can now import and use the components in your app.  
For example, to use the main form builder:

```jsx
import React from "react";
import "uni-ui-form-builder/dist/uni-ui-form-builder.css"; // Import styles
import { FormFields } from "uni-ui-form-builder";

function App() {
  return (
    <div>
      <h1>My App</h1>
      <FormFields />
    </div>
  );
}

export default App;
```

---

## 4. Customizing the Form

- You can pass your own configuration to the form builder if supported.
- Refer to the [README](../README.md) or package documentation for advanced usage, props, and customization.

---

## 5. Example: Using Other Components

You can also import and use individual components if the package exports them:

```jsx
import { UniUiInput, UniUiFileUpload } from "uni-ui-form-builder";

// Usage in your form...
```

---

## 6. Troubleshooting

- Ensure all peer dependencies are installed.
- Import the CSS file for proper styling.
- If you encounter issues, check the [GitHub repo](https://github.com/balasurendaran/UniUi) for updates or open an issue.

---

## 7. Contribution

If you want to contribute, see the [CONTRIBUTING](../README.md#contribution-guide) section in the main README.

---

Enjoy building forms with Uni UI Form Builder!