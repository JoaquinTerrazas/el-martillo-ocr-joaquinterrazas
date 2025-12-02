# El Martillo OCR Project

Digitalización y análisis de una página del periódico *El Martillo* (1916) usando la API de Claude (Vision).

## Archivos Clave
* `notebook_analysis.ipynb`: Código principal del OCR.
* `el_martillo_dataset.csv`: Datos extraídos (titulares, fechas, tipo).
* `REPORT.md`: Resumen de hallazgos.
* `/data`: Contiene la imagen original `page_01.png`.

## Cómo ejecutar
1.  Instalar librerías: `pip install -r requirements.txt`
2.  Crear archivo `.env` con tu `ANTHROPIC_API_KEY`.
3.  Correr el notebook `notebook_analysis.ipynb`.

**Autor:** Joaquin Terrazas