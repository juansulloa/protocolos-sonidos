# Temas pendientes

Lista de temas discutidos sobre los protocolos y las herramientas. Marcar cada uno al completarlo y actualizar el protocolo relacionado.

## 🗂️ Datos de campo

- [x] **Diligenciamiento de la FDS:** ampliar `locationName` para incluir país, departamento, municipio y sector o parcela, según los requerimientos de migración de la CSA ([Proceso de análisis](analisis/proceso-analisis.md)).
- [x] **Número de catálogo:** registrar en `deploymentComments` con la estructura `catalogNumber:IAvH-CSA-NUMBER` ([Proceso de análisis](analisis/proceso-analisis.md)).
- [x] **Field deployments sheet:** sacar una versión con control de contenido para evitar errores en el uso de puntos y comas en coordenadas y en el diligenciamiento de fechas y horas.

## 📊 Análisis

- [ ] **`rename_audio_files`:** definir su incorporación en `pamflow_gui`.
- [x] **`observationID`:** ajustar su generación en pamflow para garantizar unicidad entre temporadas. Estructura propuesta: `OBS-deploymentGroups-NUMBER`. -> Ajustado den versión de desarrollo pamflow 1.3.0.dev0
- [ ] **Anotaciones manuales:** definir cómo incorporar anotaciones provenientes de Raven o Spectrolipi a `observations.csv`.
- [ ] **CSA-flow:** integrar y mejorar los códigos y scripts existentes en flujos de trabajo menos fragmentados y más reproducibles.

## 📤 Sistematización

- [x] **Exportación pamDP → camtrapDP:** desarrollar la exportación de `deployments`, `media` y `observations`, independientemente de cómo se generen los datos, para facilitar su publicación en SiB Colombia. -> Ajustado den versión de desarrollo pamflow 1.3.0.dev0
- [ ] **Timestamp en Audita:** ajustar el formato a ISO 8601 para permitir la incorporación directa de anotaciones en SiB Colombia.
