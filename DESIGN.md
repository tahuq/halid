# halid design notes

These design notes explain why halid keeps its noscript stats report sorted, small and free of runtime dependencies.

Goal: noscript stats for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Relative links resolve against the base element when one is present, so this case is handled explicitly.
