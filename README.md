# Multi-Platform Matrix Build with GitHub Actions

This repository demonstrates a comprehensive GitHub Actions workflow with multi-platform matrix builds and artifact management.

## 📧 Contact Information
**Email**: 24f1000161@ds.study.iitm.ac.in

## 🎯 Project Overview

This project showcases a modern CI/CD pipeline using GitHub Actions that:
- Builds across **3 operating systems**: Ubuntu, Windows, and macOS
- Tests with **3 Node.js versions**: 16, 18, and 20
- Generates **9 parallel builds** (3 OS × 3 Node versions)
- Creates unique artifacts for each matrix combination
- Includes comprehensive artifact verification

## 🚀 Matrix Build Configuration

### Matrix Dimensions
- **Operating Systems**: 
  - `ubuntu-latest`
  - `windows-latest`
  - `macos-latest`
  
- **Node.js Versions**:
  - 16
  - 18
  - 20

### Total Combinations: 9 parallel builds

## 📦 Artifacts

Each matrix build generates a unique artifact with the naming pattern:
```
build-585192d-{os-name}-node{version}
```

### Example Artifacts:
- `build-585192d-linux-node16`
- `build-585192d-linux-node18`
- `build-585192d-linux-node20`
- `build-585192d-windows-node16`
- `build-585192d-windows-node18`
- `build-585192d-windows-node20`
- `build-585192d-macos-node16`
- `build-585192d-macos-node18`
- `build-585192d-macos-node20`

### Artifact Contents
Each artifact contains:
1. **build-output.json** - JSON file with build metadata including:
   - Operating system
   - Node.js version
   - Timestamp
   - Build ID and number
   - Commit SHA

2. **build-log.txt** - Text log with build information

## 🔧 Workflow Features

### ✅ Matrix Strategy Implementation
- Parallel execution of 9 build variants
- Custom OS naming for clear artifact identification
- Cross-platform compatibility

### ✅ Required Identifiers
- Step identifier: `matrix-585192d` included in workflow
- Artifact prefix: `build-585192d-` for all artifacts

### ✅ Artifact Management
- Uses `actions/upload-artifact@v4` for artifact uploads
- Uses `actions/download-artifact@v4` for verification
- 30-day artifact retention
- Comprehensive content verification

### ✅ Verification Job
A separate job collects and verifies all artifacts:
- Downloads all generated artifacts
- Lists artifact contents
- Verifies non-empty files
- Generates summary report

## 🏃‍♂️ Running the Workflow

The workflow triggers on:
- Push to `main` or `master` branch
- Pull requests to `main` or `master` branch
- Manual dispatch via GitHub Actions UI

### Manual Trigger:
1. Go to **Actions** tab in GitHub
2. Select **Multi-Platform Matrix Build**
3. Click **Run workflow**
4. Select branch and click **Run workflow**

## 📊 Workflow Results

After a successful run, you can:
1. View the **Actions** tab to see all 9 matrix jobs
2. Check the **Summary** for the collection report
3. Download any of the 9 artifacts from the workflow run page

## 🔍 Validation Checklist

- [x] At least 3 matrix jobs (actually 9)
- [x] At least 3 artifacts with `build-585192d` prefix (actually 9)
- [x] All artifacts contain actual content (JSON + TXT files)
- [x] Step with identifier `matrix-585192d` included
- [x] README.md with email address

## 📁 Repository Structure

```
.
├── .github/
│   └── workflows/
│       └── matrix-build.yml    # Main workflow file
├── a.js                         # Sample JavaScript file
└── README.md                    # This file
```

## 🛠️ Technologies Used

- **GitHub Actions** - CI/CD platform
- **Node.js** - Runtime environment (versions 16, 18, 20)
- **Multi-platform** - Ubuntu, Windows, macOS
- **Artifact Management** - v4 upload/download actions

## 📝 Notes

- All builds run in parallel for maximum efficiency
- Artifacts are retained for 30 days
- Each artifact includes timestamped build information
- Cross-platform shell compatibility ensured with bash

## 🎓 Learning Outcomes

This project demonstrates:
- Matrix build strategies in GitHub Actions
- Parallel job execution
- Cross-platform CI/CD
- Artifact generation and management
- Workflow verification and reporting

---

**Repository**: [Insert your GitHub repository URL here]
**Workflow File**: `.github/workflows/matrix-build.yml`
