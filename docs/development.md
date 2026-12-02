# Entwicklung

## Umgebung

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pip install fouriergrating          # optional (CPU-Wheel), oder: pip install ../FourierGrating
./scripts/run_dev.sh                # lädt bei Dateiänderungen neu
```

`FG_GUI_EXAMPLES_DIR=../FourierGrating/examples` macht die Beispiele von FourierGrating auf der Seite
*Einzelrechnung* auswählbar.

## Tests

```bash
pytest                  # ohne Löser: Ersatzmodul aus tests/conftest.py
pytest -m solver        # nur mit installiertem fouriergrating (Server-Abnahme)
ruff check src tests && ruff format --check src tests
```

* **Immer im Projekt-`.venv` testen** (`.venv/bin/python -m pytest` oder nach `source .venv/bin/activate`). Ein anderes
  Python (z. B. Miniconda) hat nicht alle Abhängigkeiten, etwa `h5py`, und lässt Tests grundlos scheitern.
* **Auf dem Server** (Tests mit echtem Löser, `-m solver` und `tests/test_real_solver.py`) braucht der CUDA-Kern die
  Bibliotheken des Dienstes, sonst scheitert der Import mit `libcudart.so.12: cannot open shared object file`. Den
  Pfad aus `LD_LIBRARY_PATH` der Dienstdatei (`deploy/fg-gui.user.service` bzw. `~/.config/systemd/user/fg-gui.service`)
  setzen: `LD_LIBRARY_PATH=<Pfad> .venv/bin/python -m pytest -m solver`. Die vollständige Suite dauert dort etwa
  12 Minuten; die Löser-Tests allein etwa 100 s.
* `fake_fg`: ersetzt `fouriergrating` durch ein Modul mit festen Ergebnissen; `no_fg`: simuliert ein fehlendes Paket.
* Seiten testet `streamlit.testing.v1.AppTest` (`tests/test_app.py`); Hintergrundjobs werden durch wiederholtes
  `at.run()` abgewartet.
* Die Streamlit-Caches (`st.cache_resource`, `st.cache_data`) werden vor jedem Test geleert.

## Neue Seite

1. Datei `src/fg_gui/pages/<name>.py` (Skript, keine Funktion nötig).
2. In `app.py` in `st.navigation` eintragen.
3. Logik in ein Modul ohne Streamlit auslagern, dort Unit-Tests.
4. Rauchtest in `tests/test_app.py`.
5. Bedienung in `docs/user_guide.md`, Status in `docs/roadmap.md`.

## Stil

Python ≥ 3.10, `ruff` (Zeilenlänge 120), Typannotationen, `from __future__ import annotations` in Modulen.
Oberfläche und Doku Deutsch, Code-Bezeichner Englisch. Regeln: [`AGENTS.md`](../AGENTS.md).
