# Rule: Strict Test Enforcement
**Activation:** Glob: `**/*.test.*`, `**/*.spec.*`
**Priority:** High

## Requirements
All generated test files **must** include:

### Consumer-Driven Contract Tests
- Define expected interface contracts before implementation
- Test the consumer's expectations, not the provider's implementation

### Boundary Validation
- Null / undefined inputs
- Empty collections
- Maximum value limits
- Type coercion edge cases
- Concurrent access (where applicable)

### Coverage Thresholds
| Metric | Minimum |
|--------|---------|
| Statements | 80% |
| Branches | 75% |
| Functions | 85% |
| Lines | 80% |

## Forbidden Patterns
- `test.skip()` without documented reason
- `expect(true).toBe(true)` (vacuous assertions)
- Tests that mutate shared global state without cleanup
- Hardcoded sleep/wait without timeout constants
