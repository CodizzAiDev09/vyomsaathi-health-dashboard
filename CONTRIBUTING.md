# Contributing

Contributions are welcome. Please keep the prototype honest: it is decision support, not a medical device.

## Workflow

1. Fork the repository and create a small feature branch.
2. Make changes in `index.html`, which currently contains all application code and styles.
3. Verify the checklist below.
4. Open a pull request describing what changed and how you tested it.

## Verification checklist

- Open `index.html` in Chrome or Edge and check the browser console for errors.
- Test all four simulation modes: Auto demo, All normal, Sudden speech loss + fatigue, and Solar storm.
- Open every view and confirm the layout works on a narrow window.
- On the Proof page, run the self-test and confirm all checks pass.
- On the Hardware page, start the test device and enable low-oxygen mode; confirm a critical alert appears.
- Confirm the assistant still works in offline fallback mode.
- Do not add medical claims, real crew data, or unverified dose recommendations.

## Style

- Match the existing compact, dependency-free JavaScript style.
- Keep the app usable from a local file with no backend.
- Prefer transparent models and visible limitations over hidden automation.
