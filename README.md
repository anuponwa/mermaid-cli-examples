# Mermaid-CLI installation

```
brew install node
```
This will install `node` and `npm`

Install `mermaid-cli` and `puppeteer`

```
npm install -g @mermaid-js/mermaid-cli
```

```
npm install puppeteer
```

If error about chrome, install:

```
npx puppeteer browsers install chrome-headless-shell
```

# Render diagram

```
mmdc -i input.mmd -o output.svg -c mermaid_config.json
```

Schema for mermaid config JSON example can be found in `mermaid_config_schema.json`
