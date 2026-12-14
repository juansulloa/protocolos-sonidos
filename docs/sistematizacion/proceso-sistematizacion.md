# Proceso de sistematización de información de análisis

!!! warning "En construcción"
    Esta sección se encuentra en elaboración y su contenido puede cambiar.

## 🦜 Sistematización SiB Colombia

- [ ] Sistematizar la información de especies en SiB Colombia (CEIBA + SiB).
- [ ] Diligenciar el [formulario I2D](https://docs.google.com/forms/d/e/1FAIpQLScVkQOoRugBoU_kbwDVtlRfmT-UzWV6_sLHnIY_ln4vKIINWQ/viewform). Este se debe completar la primera vez que se suben datos de una proyecto, o cuándo se trata de un nuevo periodo de muestreo de un mismo proyecto. En el formulario aclarar que se trata de una actualización de los datos.

### Exportar anotaciones de otras plataformas

Si el proyecto se anotó fuera de pamflow, el pipeline `export` puede usar ese archivo en lugar de las detecciones automáticas.

**1. Revisar el archivo.** Debe ser un `observations.csv` en formato pamDP:

- Tiene todas las columnas pamDP, aunque algunas estén vacías, y ninguna adicional.
- `observationID` no se repite.
- Cada `mediaID` existe en `data/output/data_preparation/media.csv`.
- `eventStart` y `eventEnd` están en segundos desde el inicio del audio (no como fecha y hora).
- `observationType` es uno de: `animal`, `rain`, `flowing water`, `wind`, `human voice`, `electro-mechanical`, `silence`, `unknown`, `unclassified`.
- `classificationMethod` es `human` o `machine`.

**2. Subir el archivo.** Cópielo en el proyecto pamflow como `data/input/observations/observations.csv` (cree la carpeta si no existe).

**3. Actualizar el catálogo.** Agregue en `conf/local/catalog.yml`:

```yaml
export_observations@pamDP:
  type: pamflow.datasets.pamDP.observations.Observations
  filepath: data/input/observations/observations.csv
```

**4. Exportar.** No es necesario ejecutar `species_detection`.

```bash
pamflow run --pipeline=data_preparation
pamflow run --pipeline=export
```

**5. Revisar el resultado** en `data/output/export/observations_gbif.csv`. Si `classificationTimestamp` venía vacío, aparecerá como `NaT`: borre esos valores antes de publicar.

Para volver a exportar las detecciones de pamflow, elimine la entrada agregada en `conf/local/catalog.yml`.

## 🎧 Sistematización CSA

- [ ] Sistematizar los audios en la CSA.
- [ ] Subir las salidas del proyecto a Zenodo.
