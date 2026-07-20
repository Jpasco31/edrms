# EDRMS Brand Assets

These assets were extracted from the v1 client (`client/src/assets/`) and gathered here for the
v2 rebuild. See [`../../PRD.md`](../../PRD.md) §9 for how each should be used.

| File | Dimensions | Size | Purpose | v2 action |
|---|---|---|---|---|
| `dentalClinicLogo.png` | 429×400 | 35.5 KB | Primary clinic logo (auth hero) | Keep; request SVG/2× |
| `clinicLogo.png` | 99×78 | 4.5 KB | Small logo / navbar mark | Keep; sidebar logo |
| `cardbg.png` | 900×600 (JPEG) | 52.1 KB | Dashboard card background | Optional; re‑export as WebP |
| `add-icon.png` | 24×24 | 390 B | "Add" action | Replace with lucide `Plus` |
| `calendar-icon.png` | 24×24 | 230 B | Calendar nav | Replace with lucide `Calendar` |
| `folder-icon.png` | 24×24 | 402 B | Records nav | Replace with lucide `Folder` |
| `eye-icon.png` | 48×48 | 720 B | Password show/hide | Replace with lucide `Eye`/`EyeOff` |
| `icon-check.png` | 48×48 | 841 B | Success / match indicator | Replace with lucide `Check` |
| `logout-icon.png` | 32×32 | 376 B | Sign out | Replace with lucide `LogOut` |

**Brand colors:** `custom-blue #189AB4` · `custom-green #6ED178` · `custom-gray #F0F0F0`
**Fonts:** Montserrat (headings), Karla (body)

**Recommendation:** keep only the logos (and optionally `cardbg`) as raster assets; swap all
small UI icons for `lucide-react`. The PNG icons are kept here purely as a visual reference of
the v1 UI.
</content>
