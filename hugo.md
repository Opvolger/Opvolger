# Hugo

## init theme (na clone)

```bash
git submodule update --init --recursive
```

## update theme

> **Let op:** dit zet Blowfish op de nieuwste versie. Het theme staat nu vast op v3.6.0,
> omdat nieuwere versies een nieuwere Hugo vereisen dan Fedora levert (0.162.1).
> Controleer eerst of je Hugo-versie (`hugo version`) binnen `min`/`max` valt van
> `[module.hugoVersion]` in `themes/blowfish/config.toml` van de nieuwe versie.

```bash
git submodule update --remote --merge
```

## run

```bash
hugo server --noHTTPCache
```

# build

```bash
hugo build --destination ../website/
```
