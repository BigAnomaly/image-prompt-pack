[Image Prompt Pack](https://apify.com/macheta/image-prompt-pack?fpr=data)

# Image Prompt Pack + Style Guide (AI) — Consistent Visual Identity Prompts

🎨 Style guide • 🖼️ Prompt variations • 🚫 Negatives

Generate a reusable **style guide** plus a pack of high-quality **image prompts** with consistent visual identity. Great for marketing teams and creators who need repeatable results across many images.

## Keywords (SEO)

image prompt generator, prompt pack, brand style guide prompts, cinematic prompt templates, consistent AI image style, creative director ai, prompt engineering

## Input

- `brandOrProject` (string)
- `visualIdentity` (string): colors, mood, lighting, do/don’t
- `useCases` (array): product hero, blog header, thumbnail…
- `count` (int)

## Output

- Dataset: one row per prompt with `use_case`, `prompt`, `negative_prompt`
- KV record: `style_guide.txt`

## Example input

```
{
  "brandOrProject": "FootSocial",
  "visualIdentity": "High-contrast sports photography, dramatic lighting, clean UI overlays, no clutter.",
  "useCases": ["thumbnail", "match highlight", "player portrait"],
  "count": 30
}
```