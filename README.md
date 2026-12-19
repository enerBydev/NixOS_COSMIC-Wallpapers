# NixOS COSMIC Wallpapers

Colección de **164 wallpapers** para NixOS / COSMIC, catalogados por contenido visual y renombrados con un esquema uniforme.

## Esquema de nombres

```
NNN-slug-descriptivo.ext
```

- **NNN** — ID secuencial (001-164), agrupado por temática.
- **slug** — descripción corta en español de lo que se ve en la imagen.
- **ext** — se conserva la extensión original (`.jpg`, `.jpeg`, `.png`).

## Colecciones

| Familia | Wallpapers |
|---|---|
| logo-nixos | 20 |
| espacio | 7 |
| paisaje-naturaleza | 11 |
| ciudad-urbano | 3 |
| 3d-cristal | 24 |
| abstracto-generativo | 39 |
| tech-geometrico | 9 |
| ilustracion-vectorial | 20 |
| minimalista-gradiente | 19 |
| fotografia-edicion | 12 |

## Mapeo

`_rename-map.csv` contiene para cada archivo: ID, nombre nuevo, nombre original, familia, tono y descripción.

## Uso rápido

```bash
# descargar
git clone https://github.com/enerBydev/NixOS_COSMIC-Wallpapers.git

# usar en NixOS (ejemplo)
mkdir -p ~/.local/share/backgrounds
cp NixOS_COSMIC-Wallpapers/*.jpg NixOS_COSMIC-Wallpapers/*.jpeg NixOS_COSMIC-Wallpapers/*.png ~/.local/share/backgrounds/
```

> Las imágenes provienen de distintas fuentes y sets (COSMIC NixOS, arte generativo, renders 3D, fotografía editada, etc.). Revisa la licencia de cada uso antes de redistribuir.
