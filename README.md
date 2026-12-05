# Monipix: Flyer Maker (`monipix-flyer-maker`)

Create structured business promo, grand opening, real estate, workshop, and event flyers with crisp typography via Monipix.

Powered by **Monipix** Remote MCP (`https://flyer-maker.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-flyer-maker-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-flyer-maker-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-flyer-maker": {
      "url": "https://flyer-maker.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Create a 3:4 grand opening flyer for a specialty coffee bar with headline 'GRAND OPENING' and details 'Sat 9AM · Free Tasting'`
- `Quote how many credits a real estate open house flyer costs`
- `Design a workshop flyer featuring my uploaded photo`

## Links
- Product page: https://monipix.com/
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
