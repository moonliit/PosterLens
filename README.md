# PosterLens: Visualizador de características visuales de posters de películas

## Integrantes
- Ore Garcia, Alejandro (100%)
- Ordoñez Del Carpio, Jyns (100%)
- Jara Cuya, Fátima (100%)
- Sullón Silva, Jesús (100%)

## Sobre los algoritmos de clustering
Archivo `clustering.py`

Estas clases no son utilizadas en el proyecto, dado a que son ineficientes por falta de optimizacion para la data.
Sin embargo, replican el mismo funcionamiento que las implementaciones de scikit-learn.

## Ejecución local

El proyecto usa `uv` para manejar dependencias (Python 3.11–3.13).

```bash
uv sync
uv run streamlit run app.py
```

Dependencias de sistema (Debian/Ubuntu, equivalentes a `packages.txt` en Streamlit Cloud):

```bash
sudo apt-get install -y libgl1 libglib2.0-0
```

## Link a la página deployeada

https://posterlens.streamlit.app/
