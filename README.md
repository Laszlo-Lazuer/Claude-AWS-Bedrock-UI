# Claude AWS Bedrock UI

## Overview
An open-source Tauri-based application to provide a desktop analogue to Claude Desktop, customized for non-technical users to interact with AWS Bedrock models via SSO authentication. The application will offer the following features:

### Core Features
- **Chat Interface**: Allows users to interact with Claude models using AWS Bedrock.
- **Model Selection**: Enables dynamic selection and switching of models.
- **Image Uploads**: Drag-and-drop and file selection for uploading images supported by the models.
- **Screenshot Mode**: System-level screenshot capture and submission to interpret models.
- **AWS Bedrock Authentication**: SSO-based authentication with validity checks and retry logic.

### Technical Stack
- **Frontend**: React or Vue.js
- **Backend**: Tauri + Rust
- **Authentication**: AWS Bedrock SSO Authentication
- **CI/CD**: GitHub Actions for multi-platform builds and release automation

## Project Phases
1. **Repository Setup**: Infrastructure, boilerplate, and initial structure.
2. **Authentication**: Establish AWS SSO token integration and retry mechanism.
3. **Core Features**: Start with chats, switching models, and supporting Bedrock API interactions.
4. **Enhancements**: Add error handling, UI polish, and multi-platform compatibility.
5. **Testing and Deployment**: Automated tests and distribution as installable binaries using Tauri.

---

## How to Get Started (Development)

1. Clone this repository:
   ```bash
   git clone https://github.com/Laszlo-Lazuer/Claude-AWS-Bedrock-UI.git
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
   ```bash
   npm run tauri dev
   ```

---

## Contribution
Contributions are welcome! To get involved, please fork this repo, make your changes, and open a pull request.