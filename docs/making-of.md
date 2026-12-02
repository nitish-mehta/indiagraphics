# How the set was made

This page explains how the 36 illustrations were produced and checked, so you can judge how far to trust them.

## Tools

- **Image model:** GPT Image 2.6, used through Higgsfield.
- **Style references:** three images from a public set of [20 Indian halftone backgrounds on Notion](https://app.notion.com/p/20-Indian-halftone-backgrounds-use-them-in-your-projects-42963102929e8030a114fd28a750d2b7) were given to the model as style references only. None of those images is part of this set.
- **Direction and review:** scene choices, prompts and the review were done by Nitish Mehta with Claude (Anthropic) as an assistant.

## Choosing the scenes

Each state and union territory gets one scene that most people from that place would recognise: a landmark, a landscape, or wildlife the region is known for. Where one frame could show more of a state, well-known elements were combined (for example the Kerala houseboat with Kochi's fishing nets).

## Prompt template

Every image used the same template, with only the scene and the caption changed:

```text
New illustration in exactly the style of the reference images: vintage Indian
travel poster printed with a coarse visible halftone dot screen and woven paper
grain, flat layered shapes, slightly muted retro print colours, soft gradient
sky with stylised puffy clouds. References are for style only, not subject.

Scene: <state or union territory>. <description of the scene>.

Wide landscape background composition with a large calm area of sky. In the
bottom left corner, a tiny neat caption reading exactly "<NAME>" in small cream
uppercase letterspaced serif type. No other text anywhere, no border, no
watermark, no people in the foreground.
```

Settings: 16:9, 2K resolution, high quality. Output is 2688 x 1520 PNG.

## Review checks

Every image was looked at at overview size, and every caption was checked zoomed in. Scenes with landmarks, flags or signage were also checked zoomed in on the main subject.

1. **Caption:** spelled correctly, using the current official name (Odisha, Puducherry, Uttarakhand; Jammu and Kashmir and Ladakh as union territories).
2. **Subject:** the landmark or landscape is recognisable and belongs to that state or union territory.
3. **Religious content:** places of worship are drawn as architecture in a landscape, with no people, and no flags or emblems that could be drawn wrongly.
4. **No maps or borders** in any image.
5. **No stray text**, signage or watermarks.

Four images were revisited after review:

| Image | Reason |
|---|---|
| Punjab | The first version showed a flag beside the Golden Temple. It was removed to avoid drawing a religious emblem or colour incorrectly. |
| Odisha | The first version drew the sea right next to the Konark Sun Temple and wheels of different sizes. |
| Madhya Pradesh | The first version placed a tiger on the lawn of the Khajuraho temples. The tiger now walks in its real habitat in Bandhavgarh. |
| Kerala | A backwaters-only alternative was tried. The version with the fishing nets was kept because it shows more of the state. |

## Known artistic liberties

These are illustrations, not survey drawings. The known departures from reality are:

- **Kerala:** combines an Alappuzha-style houseboat scene with the fishing nets best known from Kochi.
- **Tamil Nadu:** the temple tank is drawn as open water in front of the Meenakshi Temple towers. The real tank is inside the temple complex.
- **Haryana:** the chariot monument at Brahma Sarovar is simplified and does not show its figures.
- **Dadra and Nagar Haveli and Daman and Diu:** one image stands for the whole union territory and shows Diu Fort.
- **All images:** proportions, colours and the exact position of buildings are stylised.

If you find something that is wrong or could be disrespectful, please [open an issue](https://github.com/nitish-mehta/indiagraphics/issues).
