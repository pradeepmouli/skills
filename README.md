# Skills

My custom agent skills for AI coding agents. Skills follow the [Agent Skills](https://agentskills.io/) format.

## Available Skills

### type-fest

Guide for using type-fest, the essential TypeScript utility types library by Sindre Sorhus (~84M weekly npm downloads). Contains 150+ types across 5 reference files.

**Use when:**
- Working with TypeScript types and need help with type transformations
- Deep object manipulation, string template types, JSON types
- Type guards, branded/tagged types
- Writing complex TypeScript types by hand that type-fest already provides

**Categories covered:**
- Validation & Constraints (branded types, numeric ranges, require/exclude keys)
- Transformation (merge, deep modifiers, case conversion, JSON serialization)
- Inspection & Guards (type checks, conditional filtering, deep property access)
- Collections (arrays, tuples, strings, numbers, unions, async utilities)

## Installation

```bash
npx skills add pradeepmouli/skills
```

Install a specific skill:

```bash
npx skills add pradeepmouli/skills -s type-fest
```

## Skill Structure

Each skill contains:
- `SKILL.md` - Instructions for the agent
- `references/` - Supporting documentation

## License

MIT
