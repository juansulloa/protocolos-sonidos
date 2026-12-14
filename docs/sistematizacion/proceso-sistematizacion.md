# Proceso de sistematización de información de análisis

!!! warning "En construcción"
    Esta sección se encuentra en elaboración y su contenido puede cambiar.

## 🦜 Sistematización SiB Colombia

SiB Colombia recibe los datos en formato [Camtrap DP](https://camtrap-dp.tdwg.org/). El pipeline `export` de pamflow ajusta `deployments`, `media` y `observations` a ese formato y guarda los archivos en `data/output/export/`.

!!! warning "Por defecto se exportan datos sin validar"
    Sin cambios en el catálogo, `export` toma las detecciones de `species_detection`, que no han sido validadas.

El flujo habitual, que depende de cada proyecto, es:

1. Validar segmentos de las detecciones ([Validaciones manuales](../analisis/validaciones.md)).
2. Estimar un umbral para cada especie con el pipeline `detection_validation` (aún en construcción y ajustes).
3. Preparar un `observations.csv` en formato pamDP con las detecciones validadas que superen el umbral de su especie. pamflow todavía no hace este paso automáticamente.
4. Indicar ese archivo en `conf/local/catalog.yml` y ejecutar `export`, como se explica en la subsección siguiente para archivos externos.

- [ ] Sistematizar la información de especies en SiB Colombia (CEIBA + SiB).
- [ ] Diligenciar el [formulario I2D](https://docs.google.com/forms/d/e/1FAIpQLScVkQOoRugBoU_kbwDVtlRfmT-UzWV6_sLHnIY_ln4vKIINWQ/viewform). Este se debe completar la primera vez que se suben datos de una proyecto, o cuándo se trata de un nuevo periodo de muestreo de un mismo proyecto. En el formulario aclarar que se trata de una actualización de los datos.

### Exportar anotaciones de Raven o Spectrilipi

Si el proyecto se anotó en Raven o Spectrilipi, el pipeline `export` puede usar esas anotaciones en lugar de las detecciones automáticas. Primero hay que convertirlas a un `observations.csv` en formato pamDP.

**1. Revisar el archivo.** Debe ser un `observations.csv` en formato pamDP:

- Tiene todas las columnas pamDP, aunque algunas estén vacías, y ninguna adicional.
- `observationID` no se repite.
- Cada `mediaID` existe en `data/output/data_preparation/media.csv`.
- `eventStart` y `eventEnd` están en segundos desde el inicio del audio (no como fecha y hora).
- `observationType` es uno de: `animal`, `rain`, `flowing water`, `wind`, `human voice`, `electro-mechanical`, `silence`, `unknown`, `unclassified`.
- `classificationMethod` es `human` o `machine`.

**2. Subir el archivo.** Cópielo en el proyecto pamflow como `data/output/detection_validation/observations__manualval.csv` (cree la carpeta si no existe).

**3. Actualizar el catálogo.** Agregue en `conf/local/catalog.yml`:

```yaml
export_observations@pamDP:
  type: pamflow.datasets.pamDP.observations.Observations
  filepath: data/output/detection_validation/observations_manualval.csv
```

**4. Exportar.** No es necesario ejecutar `species_detection`.

```bash
pamflow run --pipeline=data_preparation
pamflow run --pipeline=export
```

**5. Revisar el resultado** en `data/output/export/observations_gbif.csv`.


## 🎧 Sistematización CSA

- [ ] Sistematizar los audios en la CSA.
- [ ] Subir las salidas del proyecto a Zenodo.
