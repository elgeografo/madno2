# MadNO2

[![Licencia: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

*Read this in [English](README.md).*

**Autoría:** Luis Izquierdo-Mesa, Carolina Echavarría-Caballero,
Fernando Sánchez Iglesias, Jose Luis Perez-Benedito, María Jesús García-García

Software de investigación desarrollado en la Universidad Politécnica de Madrid
(UPM).

MadNO2 es una plataforma web serverless para explorar, analizar y visualizar la
contaminación por dióxido de nitrógeno (NO₂) en Madrid. Cubre 24 años de datos
horarios (2001–2024) sobre una malla hexagonal y funciona íntegramente en el
navegador: no hay backend, ni API, ni servidor de base de datos.

El visor consulta directamente ficheros Parquet particionados mediante
peticiones HTTP de rango usando DuckDB-WASM, y dibuja los resultados con
deck.gl y D3.

## Aportación científico-técnica

- **Un conjunto de datos horario de NO₂ para Madrid.** Veinticuatro años de
  mediciones de las estaciones interpolados mediante kriging ordinario sobre
  una malla hexagonal H3: unos 325 millones de registros, publicados bajo
  CC BY 4.0.
- **Una arquitectura serverless para grandes datos espaciotemporales.** Las
  consultas analíticas se ejecutan en el navegador directamente sobre ficheros
  Parquet estáticos, de modo que la plataforma se despliega como ficheros
  estáticos en un servidor web, sin base de datos que mantener.
- **Un pipeline de procesado y un benchmark abiertos.** La cadena completa
  desde los datos abiertos del Ayuntamiento hasta el conjunto publicado, y una
  comparación de rendimiento entre PostgreSQL y Parquet + DuckDB para este tipo
  de consultas.

## Datos

Las observaciones primarias son las mediciones horarias de calidad del aire
publicadas por el Ayuntamiento de Madrid en su portal de datos abiertos
([datos.madrid.es](https://datos.madrid.es)), junto con el inventario de la red
municipal de vigilancia. Solo se utiliza el NO₂ (código de magnitud 8).

Esas mediciones puntuales se interpolan mediante kriging ordinario sobre celdas
H3 de resolución 9 (unos 400 m de diámetro), generando una superficie por hora:
en total unos 210.000 pasos temporales y 325 millones de registros.

El conjunto de datos derivado se publica aparte en Zenodo bajo CC BY 4.0. El
visor lo espera en `public/data/parquet`, particionado como
`year=YYYY/month=MM/data.parquet`.

## Características

- **Mapa 3D de hexágonos.** Celdas H3 dibujadas con deck.gl, con radio,
  elevación y opacidad ajustables.
- **Animación temporal.** Reproducción de secuencias por año, mes, día y hora.
- **Panel de análisis** con cinco familias de consultas sobre los Parquet:
  patrones temporales, hotspots y umbrales espaciales, eventos extremos,
  comparaciones entre años, y estadísticas descriptivas con comprobación del
  cumplimiento normativo de la UE.
- **Acceso SQL.** Cada análisis muestra la consulta DuckDB que lo genera, y
  puedes editarla, reejecutarla y exportar el resultado a CSV.
- **Interfaz bilingüe.** Inglés y español, seleccionados automáticamente según
  el idioma del navegador y conmutables desde el menú de banderas situado
  arriba a la derecha.

## Requisitos

- Node.js 18 o superior
- npm

## Puesta en marcha

```bash
git clone https://github.com/elgeografo/madno2.git
cd madno2/madno2-viewer
npm install
npm run dev
```

La aplicación queda disponible en `http://localhost:5173`.

## Compilación para producción

```bash
npm run build
```

El resultado en `dist/` es completamente estático. Sirve cualquier servidor
HTTP, con dos requisitos: debe admitir **peticiones HTTP de rango** (DuckDB-WASM
lee los Parquet por fragmentos) y conviene que sirva los datos desde el mismo
origen que la aplicación, o bien que envíe las cabeceras CORS adecuadas.

La ruta base se define en `vite.config.js`; cámbiala si despliegas bajo otro
subdirectorio.

## Estructura del repositorio

```
madno2/
├── madno2-viewer/          Aplicación web (React + Vite)
│   ├── src/components/     Componentes de interfaz, incl. panel de análisis
│   ├── src/i18n/           Catálogo de traducciones y contexto de idioma
│   ├── src/utils/          Capa de acceso a DuckDB y renderizadores D3
│   └── src/config/         Configuración de mapas, estilos y fuentes de datos
├── scripts/                Pipeline de datos (descarga, interpolación, export)
└── dockers/                Configuración opcional de PostGIS
```

El pipeline de procesado está en `scripts/`, numerado por orden de ejecución:
parsea los archivos anuales, interpola cada hora sobre la malla H3 y escribe el
conjunto Parquet particionado. Los scripts `10` a `14` contienen el benchmark
entre PostgreSQL y Parquet + DuckDB, junto con sus resultados.

## Internacionalización

Todo el texto visible está en `src/i18n/translations.js`, y los textos de ayuda
más largos en `src/i18n/helpContent.js`. El inglés es el idioma por defecto y
el de respaldo para cualquier clave que falte. Para añadir un idioma, añade su
entrada en ambos ficheros e incluye su código en `SUPPORTED_LANGUAGES`.

## Cómo citar

Si utilizas este software, cítalo así:

> Izquierdo-Mesa, L., Echavarría-Caballero, C., Sánchez Iglesias, F.,
> Perez-Benedito, J. L. y García-García, M. J. (2026). *MadNO2: A serverless
> web platform for exploring, analysing and visualising NO₂ pollution in
> Madrid (2001–2024)* [Software]. Universidad Politécnica de Madrid.
> https://github.com/elgeografo/madno2

```bibtex
@software{izquierdomesa2026madno2,
  author       = {Izquierdo-Mesa, Luis and Echavarría-Caballero, Carolina and
                  Sánchez Iglesias, Fernando and Perez-Benedito, Jose Luis and
                  García-García, María Jesús},
  title        = {{MadNO2}: A serverless web platform for exploring, analysing
                  and visualising {NO$_2$} pollution in {Madrid} (2001--2024)},
  year         = {2026},
  organization = {Universidad Politécnica de Madrid},
  url          = {https://github.com/elgeografo/madno2}
}
```

Si utilizas el conjunto de datos derivado, cita además su registro de Zenodo.
En todos los casos, reconoce al Ayuntamiento de Madrid como fuente de las
mediciones originales.

## Licencia

Código fuente publicado bajo la [licencia MIT](LICENSE). El conjunto de datos
derivado se distribuye en Zenodo bajo CC BY 4.0. Las mediciones originales son
© Ayuntamiento de Madrid.
