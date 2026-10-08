## 🛡️ Pull Request Overview

### Summary of Changes
<!-- Provide an overview of the linter rules, schema validations, or CLI improvements introduced in this PR. -->

### Type of Change
- [ ] 룰 New Lint Rule (e.g. new `SCH`, `LLM`, or `SEC` diagnostic)
- [ ] 🐛 Bug fix (fixes false positive or parser issue)
- [ ] ⚡ Performance / Handshake timeout optimization
- [ ] 📚 Documentation & usage examples
- [ ] 🧪 Tests & mock server fixtures

---

## 🔍 Verification & Test Results
- [ ] `npm run build` succeeds without TypeScript compiler errors
- [ ] `npm test` passes all diagnostic linter test suites
- [ ] Tested against sample MCP servers (e.g. stdio transport)

---

## ✅ Quality Checklist
- [ ] New diagnostic rules have corresponding rule ID documentation (`SCH-XXX`, `LLM-XXX`, `SEC-XXX`).
- [ ] Unit tests added under `test/` for positive and negative cases.
- [ ] Follows strict TypeScript typing conventions.
