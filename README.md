This document covers E2E set-up from SoapUI XML → GitHub → SSH setup → Azure DevOps Pipeline either use (Option A) → GitHub Actions (Option B).

***

# SoapUI API Test Automation (SOAP/REST)
End‑to‑end guide from SoapUI XML → GitHub (SSH) → CI Pipelines

This repository contains SoapUI Open Source test projects (`.xml`) and full instructions to:

1.  Run tests locally
2.  Version them in GitHub
3.  Configure SSH authentication
4.  Set up CI execution using
    *   **Option A: Azure DevOps Pipelines**, and/or
    *   **Option B: GitHub Actions**

This README is written to help new team members or furure reference of the entire setup.

***

# 1. Project Structure

    soap_apis/
    │
    ├── Employee.xml
    ├── LibraryAPI.xml
    ├── README.md
    └── .gitignore

*   Each `.xml` file is a **SoapUI project**.
*   They can be run individually or together in CI.

***

# 2. Running SoapUI XML Locally

## Install SoapUI Open Source

Download from official source:  
<https://www.soapui.org/downloads/soapui/>

(Windows portable ZIP version preferred for CI compatibility.)

## Run a project manually

```bash
testrunner.bat Employee.xml
testrunner.bat LibraryAPI.xml
```

To generate JUnit results:

```bash
testrunner.bat -j Employee.xml
```

***

# 3. GitHub SSH Authentication Setup (optional)

*(with dummy username for documentation)*

SSH lets you push without passwords and avoids login conflicts.

***

## Step 1 — Generate SSH key (ed25519 recommended)

Open **Git Bash**:

```bash
ssh-keygen -t ed25519 -C "dummy.user@example.com"
```

Press **Enter** to accept default path:

    /c/Users/<windows-user>/.ssh/id_ed25519

Add a **passphrase** if you want extra security.

***

## Step 2 — Start SSH agent & add key

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

***

## Step 3 — Add public key to GitHub

Display public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the whole line → go to:  
**GitHub → Settings → SSH and GPG Keys → New SSH Key**

Paste and save.

***

## Step 4 — Test SSH connection

```bash
ssh -T git@github.com
```

You should see:

    Hi dummy-user! You've successfully authenticated…

***

## Step 5 — Set remote repo to SSH URL

Inside your repo folder:

```bash
git remote set-url origin git@github.com:dummy-user/your-repo.git
```

***

#  4. Push Your SoapUI Project to GitHub

From your repo folder:

```bash
git add .
git commit -m "Initial commit - SoapUI projects"
git push -u origin master
```

If asked for passphrase, enter the one you created.

***

#  5. CI/CD Setup — OPTION A (Azure DevOps Pipeline)

Azure DevOps lets you run SoapUI XML automatically on every commit.

***

## Step A1 — Create Azure DevOps Organization & Project

Go to: **<https://dev.azure.com>**

Create:

*   Organization
*   Project

***

## Step A2 — Connect GitHub Repository

In DevOps → **Project Settings → Service Connections**  
→ New Service Connection → GitHub → Authorize.

***

## Step A3 — Add `azure-pipelines.yml` to your repository

Create this file in repo root:

```yaml
trigger:
- master

pool:
  vmImage: 'windows-latest'

variables:
  SOAPUI_VERSION: '5.7.0'
  SOAPUI_ZIP: 'SoapUI-5.7.0.zip'
  PROJECT_DIR: '$(Build.SourcesDirectory)'
  REPORT_DIR: '$(Build.SourcesDirectory)\reports'

steps:
- checkout: self

- task: PowerShell@2
  displayName: 'Download SoapUI Open Source'
  inputs:
    targetType: 'inline'
    script: |
      $url = "https://s3.amazonaws.com/downloads.eviware/soapuios/$(SOAPUI_VERSION)/$(SOAPUI_ZIP)"
      Invoke-WebRequest -Uri $url -OutFile "$(Build.SourcesDirectory)\$(SOAPUI_ZIP)"
      Expand-Archive "$(Build.SourcesDirectory)\$(SOAPUI_ZIP)" -DestinationPath "$(Build.SourcesDirectory)\soapui" -Force

- task: PowerShell@2
  displayName: 'Run Employee.xml'
  inputs:
    targetType: 'inline'
    script: |
      mkdir "$(REPORT_DIR)\Employee" -Force | Out-Null
      cd "$(Build.SourcesDirectory)\soapui\bin"
      ./testrunner.bat -j -f "$(REPORT_DIR)\Employee" "$(PROJECT_DIR)\Employee.xml"

- task: PowerShell@2
  displayName: 'Run LibraryAPI.xml'
  inputs:
    targetType: 'inline'
    script: |
      cd "$(Build.SourcesDirectory)\soapui\bin"
      ./testrunner.bat -j -f "$(REPORT_DIR)\LibraryAPI" "$(PROJECT_DIR)\LibraryAPI.xml"

- task: PublishTestResults@2
  inputs:
    testResultsFormat: 'JUnit'
    testResultsFiles: '**/TEST-*.xml'
    searchFolder: '$(REPORT_DIR)'
    failTaskOnFailedTests: true

- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: '$(REPORT_DIR)'
    ArtifactName: 'soapui-reports'
```

***

## Step A4 — Create Pipeline

Azure DevOps → Pipelines → New Pipeline → GitHub → Select Repo → Use existing YAML.

Run → view test logs and results.

***

# ☁️ 6. CI/CD Setup — OPTION B (GitHub Actions)

GitHub Actions can also execute SoapUI test suites.

***

## Step B1 — Create workflow file

Create:

    .github/workflows/soapui.yml

Add:

```yaml
name: SoapUI CI

on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]

jobs:
  soapui:
    runs-on: windows-latest

    steps:
      - uses: actions/checkout@v4

      - name: Download SoapUI
        shell: pwsh
        run: |
          Invoke-WebRequest -Uri https://s3.amazonaws.com/downloads.eviware/soapuios/5.7.0/SoapUI-5.7.0.zip -OutFile soapui.zip
          Expand-Archive soapui.zip -DestinationPath soapui

      - name: Run Employee.xml
        shell: pwsh
        run: |
          mkdir reports\Employee -Force
          cd soapui\bin
          ./testrunner.bat -j -f "$pwd\..\..\reports\Employee" "$pwd\..\..\Employee.xml"

      - name: Run LibraryAPI.xml
        shell: pwsh
        run: |
          cd soapui\bin
          ./testrunner.bat -j -f "$pwd\..\..\reports\LibraryAPI" "$pwd\..\..\LibraryAPI.xml"

      - name: Upload test reports
        uses: actions/upload-artifact@v4
        with:
          name: soapui-reports
          path: reports/**

      - name: Publish JUnit Summary
        uses: mikepenz/action-junit-report@v4
        if: always()
        with:
          report_paths: 'reports/**/TEST-*.xml'
```

***

# 🧹 7. Troubleshooting

## Merge errors (first push)

Use:

```bash
git pull origin master --allow-unrelated-histories
git push -u origin master
```

## Invalid SSH key

Re-add:

```bash
ssh-add ~/.ssh/id_ed25519
```

## Test failures in CI

Check JUnit files under:

    reports/Employee/TEST-*.xml
    reports/LibraryAPI/TEST-*.xml

***

# 8. Summary

| Step                         | Completed  |
| ---------------------------- | ---------- |
| SoapUI XML imported & tested | ✅          |
| Git repo initialized         | ✅          |
| SSH configured               | ✅          |
| GitHub repo pushes via SSH   | ✅          |
| Azure DevOps Pipeline setup  | ✅ Option A |
| GitHub Actions CI setup      | ✅ Option B |