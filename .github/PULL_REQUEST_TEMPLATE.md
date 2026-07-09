<!-- Thanks for contributing! Keep PRs focused — one concern each. -->

## What & why

<!-- What does this change, and why? Link any related issue (Fixes #…). -->

## Checklist

- [ ] Discussed in an issue first (for non-trivial changes)
- [ ] `ansible-lint` passes clean (production profile)
- [ ] Preserves the posture (deny-by-default vars, no DNS/route side-effects,
      `no_log` on auth-key tasks, no `firewall-cmd --reload`)
- [ ] No site-specific values in tracked files (placeholders only)
- [ ] Applied on a real host: `site.yml` → `verify.yml` → re-apply reports changed=0
- [ ] Updated `README.md` if behavior or variables changed

## Notes / test output

<!-- Paste the verify.yml summary or relevant output. Do NOT include auth keys
     or real hostnames/IPs. -->
