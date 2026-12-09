# Estadística descriptiva de carteras de inversión

Proyecto de análisis estadístico descriptivo de los rendimientos de cinco empresas del sector de la cosmética y la belleza: Estée Lauder (EL), e.l.f. Beauty (ELF), Coty (COTY), ODDITY Tech (ODD) y Yatsen Holding (YSG).

El estudio utiliza datos históricos de Yahoo Finance para el período de noviembre de 2025 a octubre de 2026. A partir de esos datos se calculan los rendimientos mensuales y se construyen diez carteras equiponderadas de tres acciones. El análisis incluye rendimientos acumulados, rentabilidad media, volatilidad, relación entre rentabilidad y riesgo y distribución de los rendimientos.

## Archivos

- Informe fuente en R Markdown (`.Rmd`).
- Informe final en PDF (`.pdf`).

## Reproducir el análisis

1. Instala R y los paquetes `quantmod` y `rmarkdown`:

   ```r
   install.packages(c("quantmod", "rmarkdown"))
   ```

2. Abre el archivo `.Rmd` en RStudio y usa **Knit** para generar el informe. Para producir el PDF se necesita una instalación de LaTeX con XeLaTeX.

El informe descarga los precios desde Yahoo Finance al ejecutarse y guarda los datos consolidados en `datos_originales.csv` en el directorio de trabajo. Por ello, la reproducción depende de la disponibilidad de Yahoo Finance y de los datos que esta fuente proporcione.
