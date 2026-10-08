# Contributing to mcp-verify 🛡️

Thank you for contributing to **mcp-verify**! Model Context Protocol (MCP) tooling safety and reliability rely on clear community standards.

---

## 🛠️ Local Development

1. **Clone the repo:**
   ```bash
   git clone https://github.com/Pranav-Nexus/mcp-verify.git
   cd mcp-verify
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Build & Test:**
   ```bash
   npm run build
   npm test
   ```

---

## 📐 Rule Architecture

When creating a new lint rule:
1. Categorize under:
   - `SCH`: Schema & JSON Schema strictness
   - `LLM`: Prompt discoverability & model tokenization hygiene
   - `SEC`: Safety gates & context window budgeting
2. Ensure clear diagnostic message and actionable fix recommendation string.
3. Add a corresponding test case in `test/linter.test.ts`.

---

## 🚀 Pull Request Etiquette

- Use Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`).
- Verify all tests pass locally before pushing.
