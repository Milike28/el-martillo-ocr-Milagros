# El Martillo OCR - Análisis de Periódico Histórico

Este proyecto utiliza la API de Claude (Anthropic) para realizar OCR (Reconocimiento Óptico de Caracteres) en páginas del periódico histórico "El Martillo" y analizar su contenido.

## 📋 Descripción

El proyecto procesa imágenes de páginas del periódico "El Martillo", extrae información estructurada mediante OCR usando la API de Claude, y genera análisis y visualizaciones del contenido.

## 🚀 Características

- **OCR Avanzado**: Utiliza Claude Sonnet 4.5 para extraer texto de imágenes históricas
- **Análisis Estructurado**: Extrae fecha, número de edición, titulares, secciones y contenido
- **Visualizaciones**: Genera gráficos y tablas de análisis
- **Exportación**: Guarda los datos en formato CSV para análisis posterior

## 📁 Estructura del Proyecto

```
el-martillo-ocr/
├── data/
│   └── el_martillo/
│       └── page_01.png          # Imágenes del periódico
├── output/
│   ├── el_martillo_dataset.csv  # Datos extraídos
│   └── visualizations/          # Gráficos generados
├── analysis.ipynb               # Notebook principal
├── .env                         # Variables de entorno (API key)
├── requirements.txt             # Dependencias
└── README.md                    # Este archivo
```

## 🔧 Instalación

### Prerequisitos

- Python 3.9 o superior
- Jupyter Notebook o VS Code con extensión de Python

### Pasos de Instalación

1. **Clonar o descargar el repositorio**

2. **Crear un entorno virtual (recomendado)**
   ```bash
   python -m venv venv
   ```

3. **Activar el entorno virtual**
   - Windows:
     ```bash
     venv\Scripts\activate
     ```
   - macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Instalar dependencias**
   ```bash
   pip install -r requirements.txt
   ```

5. **Configurar la API Key**
   - El archivo `.env` ya debe contener tu API key de Anthropic
   - Si no, crea un archivo `.env` con:
     ```
     ANTHROPIC_API_KEY=tu_api_key_aquí
     ```

## 📊 Uso

1. **Coloca tus imágenes** en la carpeta `data/el_martillo/`
   - Nombra las imágenes como: `page_01.png`, `page_02.png`, etc.

2. **Abre el notebook**
   ```bash
   jupyter notebook analysis.ipynb
   ```
   O ábrelo con VS Code

3. **Ejecuta todas las celdas** en orden (Run All)

4. **Revisa los resultados**:
   - CSV generado en `output/el_martillo_dataset.csv`
   - Visualizaciones mostradas en el notebook

## 📈 Resultados

El análisis genera:
- **Dataset CSV**: Con todos los artículos, titulares, fechas y contenido extraído
- **Visualizaciones**: Gráficos de barras mostrando distribución de contenido por sección
- **Análisis estadístico**: Conteo de artículos, secciones más comunes, etc.

## 🛠️ Tecnologías Utilizadas

- **Anthropic Claude API**: Para OCR avanzado con IA
- **Python 3.9+**: Lenguaje principal
- **Pandas**: Manipulación y análisis de datos
- **Matplotlib/Seaborn**: Visualización de datos
- **Jupyter Notebook**: Entorno de desarrollo interactivo


---
