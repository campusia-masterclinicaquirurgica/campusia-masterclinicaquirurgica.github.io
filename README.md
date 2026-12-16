# CampusIA Clínica y Quirúrgica

Catálogo de apps de aprendizaje para el **Máster Universitario en Investigación Clínica y Quirúrgica** de la Universidad Miguel Hernández de Elche: una app por asignatura, a partir de su guía docente.

Es una iniciativa de innovación docente, no la web oficial del máster ([ficha de la UMH](https://www.umh.es/contenido/Estudios/:tit_m_110/datos_es.html), [web del máster](https://masterclinicaquirurgica.umh.es/)).

Las apps son para aprender, con casos y datos ficticios. No sirven para decidir sobre pacientes reales.

## Organización

- Cada app tendrá su repositorio, `umh<código>` (por ejemplo `umh617`), y se publicará en `https://campusia-masterclinicaquirurgica.github.io/umh<código>/`.
- Cada app es un solo HTML, en español (por defecto), inglés y portugués. Funciona sin clave de IA; la clave del estudiante activa un tutor estructurado según Kestin et al. (2025), [doi:10.1038/s41598-025-97652-6](https://doi.org/10.1038/s41598-025-97652-6).

## Actualizar el portal

`index.html` se genera; no se edita a mano.

```bash
python3 herramientas/build_portal.py
```

| Fichero de `datos/` | Contenido |
|---|---|
| `asignaturas.json` | Código UMH, semestre, módulo, ECTS y nombre en es/en/pt |
| `profesorado.csv` | Profesorado de la ficha UMH 2026-27, rol y ORCID |
| `publicadas.json` | Por app publicada: `url`, `repo`, `doi`, `version`, `anio`, `desc` y `titulo` (es/en/pt) y, si no firma todo el profesorado, `autores` (lista de apellidos) |

Mientras una app no está publicada, la tarjeta muestra al profesorado como profesorado, no como autor.

## Criterios de los datos

- Códigos, ECTS, semestre y profesorado proceden de las fichas de la UMH del curso 2026-27. La web del máster todavía enlaza códigos antiguos (622, 624, 625 y 8277), que aquí no se usan.
- Solo se muestra un ORCID cuando está verificado; el resto figura como «sin verificar» en `profesorado.csv`.
- No se incluye a quien la ficha marca como no vigente.

## Licencia

MIT. Véase [LICENSE](LICENSE).
