# Hugo

## init theme (na clone)

```bash
git submodule update --init --recursive
```

## update als je achter loopt met wat vast staat gepind

Ik gebruik deze repo op meerdere machines, soms wil je alleen bijwerken waar hij op moet staan.

```bash
git submodule update --init themes/blowfish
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
