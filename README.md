# Magiczny las — shadery w Unity

Projekt shaderów w **Unity**: stylizowana, baśniowa scena leśna, w której główną rolę grają materiały, oświetlenie i efekty powierzchni.

### Zakres projektu

- Scena lasu z modelami roślin i grzybów.
- Autorskie materiały i shadery (**ShaderLab**) budujące „magiczny” klimat sceny.
- Dobór oświetlenia i kolorystyki pod efekt czasu rzeczywistego.

### Technologie

Unity, ShaderLab, C#, materiały, oświetlenie sceny 3D.

### Co pokazuje ten projekt

Znajomość pipeline'u renderowania Unity od strony materiałów i shaderów oraz budowania nastroju sceny środkami graficznymi.

### Jak pobrać i otworzyć — ważne: Git LFS

**Nie pobieraj projektu jako ZIP z GitHuba** — modele grzybów (.fbx) i tekstury (.tif) są zapisane przez Git LFS i w ZIP-ie znajdą się tylko pliki-wskaźniki. Zainstaluj Git LFS (git-lfs.com), a potem:

```bash
git clone https://github.com/anusieqq/Magiczny-las.git
cd Magiczny-las
git lfs install
git lfs pull
```

Wymagany **Unity 6000.4.0f1** (Unity Hub) — starsze wersje Unity nie otworzą projektu. Dodaj folder projektu w Unity Hub, otwórz go i poczekaj na import (repozytorium ma około 695 MB, pierwszy import może potrwać kilkanaście minut). Główna scena: `Assets/Scenes/SampleScene.unity`.
