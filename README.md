# 📊 Estadística descriptiva de carteras de inversión

**¿Qué cambia cuando combinamos acciones de un mismo sector?**

Un análisis en R de rentabilidad, volatilidad y distribución de cinco empresas de cosmética y belleza.

---

## El proyecto, de un vistazo

| | |
|---|---|
| **Período analizado** | Noviembre de 2025 – octubre de 2026 |
| **Activos** | Estée Lauder (`EL`), e.l.f. Beauty (`ELF`), Coty (`COTY`), ODDITY Tech (`ODD`) y Yatsen Holding (`YSG`) |
| **Carteras** | 10 combinaciones equiponderadas de 3 acciones |
| **Datos** | Precios históricos de Yahoo Finance; 12 rendimientos mensuales |
| **Herramientas** | R, `quantmod` y R Markdown |

El informe descarga precios diarios ajustados, calcula rendimientos mensuales y compara las acciones y carteras mediante rendimientos acumulados, media, desviación estándar, gráficos de distribución y pruebas de normalidad.

## 📈 El resultado más llamativo

La composición de la cartera marca una diferencia importante: al cierre del período, **EL–ELF–COTY** obtuvo el mayor rendimiento acumulado (**+3,33 %**), mientras que **COTY–ODD–YSG** registró el menor (**−38,29 %**).

![Comparación de los rendimientos acumulados extremos al final del período](resumen-rendimiento.svg)

> **Diversificar redujo la volatilidad observada:** las diez carteras tuvieron una desviación estándar inferior a la de cualquiera de las cinco acciones individuales. Aun así, una volatilidad menor no garantiza una rentabilidad positiva.

### Otros datos destacados

- **Mayor rentabilidad media mensual entre las carteras:** EL–ELF–COTY, con **1,41 %**; también fue la de mayor volatilidad (**15,24 %**).
- **Menor volatilidad entre las carteras:** EL–ODD–YSG, con **9,43 %**; su rentabilidad media mensual fue **−2,49 %**.
- **Entre las acciones individuales:** EL obtuvo la mayor media mensual (**2,41 %**) y ODD la mayor volatilidad (**23,46 %**).

## 🧭 Cómo se hizo

```mermaid
flowchart LR
    A["Yahoo Finance<br/>precios diarios"] --> B["Precios ajustados<br/>de fin de mes"]
    B --> C["Rendimientos<br/>mensuales"]
    C --> D["5 acciones"]
    C --> E["10 carteras<br/>equiponderadas"]
    D --> F["Rentabilidad · riesgo<br/>distribución · normalidad"]
    E --> F
```

## 📁 Archivos

- `Estadística descriptiva de carteras de inversión. Sofía Serrano.Rmd` — código y explicación reproducible del análisis.
- `Estadística descriptiva de carteras de inversión. Sofía Serrano.pdf` — informe final.
- `resumen-rendimiento.svg` — gráfico resumen de los resultados acumulados extremos.

## ▶️ Reproducir

1. Instala R y los paquetes necesarios:

   ```r
   install.packages(c("quantmod", "rmarkdown"))
   ```

2. Abre el archivo `.Rmd` en RStudio y pulsa **Knit**. Para generar el PDF necesitas una instalación de LaTeX que incluya XeLaTeX.

Al ejecutarse, el informe vuelve a consultar Yahoo Finance y guarda `datos_originales.csv` en el directorio de trabajo. Los resultados pueden variar si la fuente actualiza los datos.

## ⚠️ Alcance

El análisis es descriptivo y se basa en solo **12 observaciones mensuales**. Sus resultados corresponden al período estudiado; no son una predicción ni una recomendación de inversión.
