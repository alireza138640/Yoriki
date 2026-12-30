Yorki --- Project Memory
This file preserves the current project context so future development sessions can continue without repeatedly reconstructing decisions.
Project overview
Project name: Yorki
Purpose: A Windows desktop application for translating manga/comics with a locally run AI-assisted workflow.
Yorki is intended to be a practical manga translation tool, not a generic chatbot. Its goal is to let users process manga pages from text detection through translation and final export.
Target environment
Operating system: Windows
Language: Python
Python version: 3.11.9 (the working virtual environment was created with Python 3.11; Python 3.14 is also installed but should not be assumed compatible)
UI framework: PySide6 with qfluentwidgets
Do not replace the desktop UI with: Electron, a web UI, or WinUI 3
Hardware available for development/testing: 16 GB RAM, NVIDIA RTX 3050 Laptop GPU with 6 GB VRAM
Compute strategy: Prefer CUDA when available, provide CPU fallback, and report CUDA/VRAM availability clearly.
Model storage allowance: Approximately 100 GB.
Intended processing workflow
Load manga pages/images.
Detect speech bubbles and text regions.
Run OCR (optical character recognition).
Translate recognized text.
Remove original text using image inpainting.
Typeset translated text into the cleaned bubbles.
Preview and export the finished pages.
Language requirements
Japanese is the default source language.
Korean and Chinese should also be selectable.
English and Persian are target languages.
Persian output must support right-to-left (RTL) text and correct bidirectional text (bidi) handling.
Translation style may take the manga genre into account.
Community translations should only be used after explicit user approval.
Local AI and performance
The application should support local inference rather than depending entirely on cloud services.
CUDA acceleration should be used when supported.
CPU fallback must remain available.
Show useful hardware/runtime information, especially GPU and VRAM status.
Balance translation quality, speed, and memory use for a 6 GB laptop GPU.
Existing technical context
A previous working environment used Python 3.11.9.
PyTorch was reported as 2.11.0+cu130, with CUDA available in that environment.
OpenCV 5.0.0 was available.
The project has been associated with the repository meangrinch/MangaTranslator.
A previous local project path was D:\Manga\MangaTranslator.
A prior launch attempt using app.py --open-browser encountered an error involving core._version. This should be investigated if that codebase is resumed; do not assume it is already fixed.
These are historical notes, not proof that the current working tree still has the same files or dependency versions. Verify the actual project before changing code.
Product and UX direction
Product/brand name: Yorki
The app is a Windows desktop application.
Small application icons are needed in 16×16 and 32×32 sizes.
The interface should make the manga-processing pipeline understandable and manageable.
Do not silently remove local processing, language options, or Persian RTL support when refactoring.
Development rules and collaboration preferences
When changing a code file, provide the entire updated file, not isolated snippets or partial replacement sections.
Explain steps clearly and in order, without turning explanations into textbook chapters.
Include Persian explanations for important English technical terms.
Avoid inventing completed features, test results, repository history, or project status.
Before making structural changes, inspect the existing code and preserve working behavior.
Distinguish confirmed implementation from planned features.
Open-source publication status
Current known status: The user has not yet created a public GitHub repository for Yorki.
Before applying to an open-source maintainer program: 1. Confirm the user owns or is authorized to publish all code and assets. 2. Check licenses for dependencies, models, datasets, fonts, and bundled assets. 3. Remove secrets, API keys, personal paths, credentials, and private data. 4. Add a useful README with installation, supported languages, workflow, hardware requirements, and limitations. 5. Add a license only after choosing one deliberately. 6. Publish a working, reviewable project and maintain it through genuine development. 7. Apply only when the project and the user's maintainer role meet the program's actual eligibility requirements.
Do not create a misleading public repository or claim activity that did not happen just to qualify for a benefit.
Immediate next step
Inspect the current Yorki source folder and establish its real state: - Which source files exist? - Does the application launch? - Which pipeline stages are implemented and working? - Which models and dependencies are required? - Are there licensing or redistribution restrictions?
Then prepare a clean, reproducible first public release.
