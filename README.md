# 📄 Manuscript Typesetter - Claude Code Skill

An automated academic typesetting skill for Claude Code. This tool acts as a professional typesetting engineer, converting original research manuscripts (Markdown, Word, etc.) into perfectly formatted Word documents that strictly adhere to a specified target journal or institutional template.

## ✨ Core Features
- **Strict Format Inheritance:** Precisely extracts heading hierarchies, font styles, paragraph alignments, and figure/table rules from your target template.
- **Lossless Content Conversion:** Utilizes an XML intermediary to ensure "zero tampering" and "zero omissions" of your original text, data, and references.
- **Automated Local Rendering:** Directly invokes local Python (`python-docx`) or `pandoc` scripts via terminal commands to generate the final Word document.
- **Absolute Content Lock:** Guarantees that the underlying text, logic, and word count remain 100% identical to your draft.

## 🚀 Installation Guide

Because this skill is built on the Claude Code Agent Skills standard, you can easily install it locally:

1. Open your terminal and create a directory for the skill in Claude's global skills folder:
   ```bash
   mkdir -p ~/.claude/skills/manuscript-typesetter
