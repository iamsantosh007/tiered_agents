# Versioning

Every change to the skill (`skills/`) bumps the version in both
`.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`, in the same commit.
Keep the two in sync. Use semver:
- patch (1.1.0 -> 1.1.1): wording fixes, clarifications, no change in behaviour
- minor (1.1.0 -> 1.2.0): new step, rule or capability
- major (1.x -> 2.0.0): removes or changes existing behaviour users rely on

README-only changes do not bump the version.
