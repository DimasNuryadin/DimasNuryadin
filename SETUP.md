# Setup — Midnight Blue

1. Copy README.md, assets/, and .github/workflows/snake.yml into the profile repository DimasNuryadin/DimasNuryadin. Review changes before committing.
2. Enable GitHub Actions if necessary. Run **Contribution snake** manually from the Actions tab. The workflow publishes to the `output` branch and refreshes daily at 00:00 UTC (07:00 WIB). It requires repository policy to permit contents write.
3. After successful generation, replace the SNAKE comment in README.md with:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DimasNuryadin/DimasNuryadin/output/github-snake-dark.svg" />
  <img alt="Animated GitHub contribution snake" src="https://raw.githubusercontent.com/DimasNuryadin/DimasNuryadin/output/github-snake.svg" width="100%" />
</picture>
```

The header contains native SVG animation; static rendering remains readable. Skill Icons and GitHub Readme Stats are external services and may be unavailable. Project cards and header/footer are local SVGs. Review the third-party GitHub Actions and pin them to reviewed commit SHAs before enabling if desired. The output branch is reserved for generated assets; check that it does not contain important files before running. No workflow has been executed or committed. Project descriptions are based on public repository READMEs, not runtime testing.
