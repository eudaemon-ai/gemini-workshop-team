# Welcome to the Workshop!

This guide will walk you through installing the Gemini CLI, the primary tool for this workshop. Please follow the instructions for your operating system.

---

## 1. Installation

The Gemini CLI is distributed as a single executable file.

### ➤ For macOS and Linux

You can install the Gemini CLI by running the following command in your terminal. This will download the installer, run it, and place `gemini` on your system's PATH.

```bash
curl -sS https://storage.googleapis.com/cloud-sdk-release/install_google_cloud_sdk.bash | bash
```

**After the script finishes, you MUST restart your terminal or run `source ~/.bashrc` (or `source ~/.zshrc` if you use Zsh) for the changes to take effect.**

To verify the installation, run:
```bash
gemini --version
```

### ➤ For Windows

1.  **Download the Installer:** [Click here to download the Windows installer.](https://dl.google.com/dl/cloudsdk/channels/rapid/GoogleCloudSDKInstaller.exe)
2.  **Run the Installer:** Launch the downloaded `.exe` file and follow the on-screen instructions. We recommend keeping the default settings.
3.  **Start the Gemini CLI:** Once the installation is complete, a terminal window will open, pre-configured to use the tool. You can also launch it from the Start Menu by searching for "Google Cloud SDK Shell".

To verify the installation, run:
```powershell
gemini --version
```

---

## 2. Authentication

Before you can use Gemini, you need to log in with your Google account.

1.  Open a new terminal (or the Google Cloud SDK Shell on Windows).
2.  Run the following command:

    ```bash
    gemini auth login
    ```

3.  This command will open a new browser window, asking you to log in and grant permission. Please follow the prompts to complete the authentication.

---

## 3. Getting Started with the Workshop

You're all set!

To begin the workshop, simply open the `README.md` file in this directory. It contains the full curriculum and step-by-step instructions.

Happy learning!
