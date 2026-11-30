# Práctica 4 — Exploración y validación con pandas + regex

**Programación para Ciencia de Datos**

**Asignada:** vie 6-nov · **Enunciado publicado:** dom 29-nov · **Entrega:** mar 8-dic
**Temas:** Pandas (lectura, selección, filtrado, `groupby`), Regex con el accessor `.str`

---

## Contexto

Las prácticas 1 a 3 abrieron el archivo a mano, partieron cada línea y
localizaron las columnas por nombre en el encabezado. Esta vez `pd.read_csv` hace
todo eso en una línea, y lo que te toca a ti es lo que de verdad importa:
**medir qué tan sucio está tu dataset**, columna por columna, y dejarlo por
escrito en números que cuadren.

Esta práctica es un **diagnóstico**, no una limpieza. Nada de lo que reportes
aquí modifica el archivo. Es a propósito: no se arregla lo que todavía no
acabaste de medir, y el reporte que entregues es contra lo que se va a comparar
la limpieza después.

> **Sobre cómo está escrito este enunciado.** Igual que en la P3: se te dice
> **qué** tiene que entregar tu programa y **con qué reglas**, no qué funciones
> teclear. Las herramientas están todas en los notebooks de las semanas 8, 9 y
> 10; decidir cuál usar en cada paso es parte de la práctica.

## Archivo de entrada

`datos/{tema}-ruido.csv` — el mismo de las prácticas anteriores, con las ~103,000
filas.

> **Importante sobre el formato:** las columnas están separadas por `|` (barra
> vertical, *pipe*), **no por comas** — `direccion` y `<texto>` contienen comas
> dentro de su propio contenido. Al leer con pandas hay que pasarle el separador
> explícitamente: `pd.read_csv(ruta, sep="|")`.
>
> Si lo olvidas, pandas **no se queja**: te devuelve una tabla de **una sola
> columna** cuyo nombre es toda la cabecera pegada. Si tu `df.shape` dice
> `(103000, 1)`, es esto.

> **Y el archivo correcto es el de ~103,000 filas**, no la muestra `_100.csv`. En
> la P1 le pasó a dos equipos, en la P2 a uno y en la P3 a ninguno. Antes de
> entregar, revisa que `dimensiones.filas` ronde las 103,000.

## Entregable

```
pcd-{tema}-{seed}/
└── practica4/
    ├── src/
    │   └── exploracion_pandas.py
    └── resultados/
        └── exploracion.json
```

## Salida esperada: `exploracion.json`

Los nombres de los campos son **literales**: así se revisan. Los números de abajo
son de ejemplo, no los tuyos.

```json
{
  "archivo": "{tema}-ruido.csv",
  "pareja": "{nombres de los dos integrantes}",
  "seed": 3,

  "dimensiones": {
    "filas": 103000,
    "columnas": 9
  },

  "valores_faltantes": {
    "total": 32982,
    "por_columna": {
      "id": 0,
      "{col_categorica}": 4130,
      "{col_numerica_1}": 4134,
      "{col_numerica_2}": 4128,
      "timestamp": 4116,
      "{col_texto}": 4105,
      "email": 4121,
      "telefono": 4131,
      "direccion": 4117
    }
  },

  "duplicados": {
    "n_filas_duplicadas": 3000,
    "porcentaje": 2.91
  },

  "agrupacion_por_categoria": {
    "columna": "{col_categorica}",
    "promedio_numerica_1_por_categoria": {
      "Laptop": 1907.41,
      "LAPTOP": 1875.07,
      "laptop": 2675.35
    },
    "categoria_promedio_mas_alto": {
      "valor": "laptop",
      "promedio": 2675.35
    },
    "categoria_promedio_mas_bajo": {
      "valor": "audifonos",
      "promedio": 1408.57
    }
  },

  "validacion_email": {
    "patron_usado": "^[^@\\s]+@[^@\\s]+\\.[a-zA-Z]{2,}$",
    "total_no_nulos": 98879,
    "validos": 90997,
    "invalidos": 7882,
    "porcentaje_invalidos": 7.97,
    "ejemplos_invalidos": ["josemartinez36@@yahoo.com", "andrea.morales22@gmail",
                           "maria.gonzalez28 @ outlook.com", "renatacastro86@outlook",
                           "maria.morales45gmail.com"]
  },

  "validacion_telefono": {
    "patron_usado": "^\\d{2}-\\d{4}-\\d{4}$",
    "total_no_nulos": 98869,
    "validos": 88986,
    "invalidos": 9883,
    "porcentaje_invalidos": 10.0,
    "ejemplos_invalidos": ["+52 80-6223-8242", "59-7891-2", "31-2701-3",
                           "(88) 0893-4955", "(40) 6516-8227"]
  },

  "comparacion_con_p2": {
    "promedio_numerica_1_p2_python": 1810.47,
    "promedio_numerica_1_p4_pandas": 1810.47,
    "diferencia": 0.0,
    "nota": "{tu explicacion de por que coinciden o por que no}"
  }
}
```

## Instrucciones

### 1. Cargar y reportar dimensiones

Lee el CSV con el separador correcto y reporta `filas` y `columnas`.

Localiza tus columnas **por su nombre**, no por posición: el orden de las
columnas depende de tu semilla y no es el mismo que el de la tabla de este
enunciado.

### 2. Contar los valores faltantes

`total` es el número de **celdas** vacías en toda la tabla, y `por_columna` el
desglose. Las nueve columnas van en el diccionario, incluidas las que tienen
cero.

> **Verificación:** la suma de los valores de `por_columna` tiene que dar
> exactamente `total`. Si no da, estás contando dos cosas distintas.

### 3. Contar las filas duplicadas

`n_filas_duplicadas` son las filas **idénticas en las nueve columnas**, contando
las repeticiones y no la primera aparición. El `porcentaje` es sobre el total de
filas.

> **Y de una vez compara** `df.duplicated().sum()` contra
> `df["id"].duplicated().sum()`. Si los dos números no coinciden, tienes filas
> con el mismo `id` y datos distintos. No se pide en el JSON, pero si te pasa,
> dilo en tu README: es un hallazgo.

### 4. Promedio de `<numerica_1>` por `<categorica>`

Agrupa por tu columna categórica y calcula el promedio de tu primera numérica.
Reporta la tabla completa, la categoría con el promedio **más alto** y la del
**más bajo** —cada una con su nombre **y** su promedio.

> **Vas a ver muchas más categorías de las que tiene tu tema**, porque la
> columna todavía trae `"Laptop"`, `"LAPTOP"`, `"laptop"` y `" Laptop "` como
> valores distintos. **Eso es correcto y así se entrega**: la P4 es el
> diagnóstico de antes de limpiar. La normalización es de la P5, y la gracia
> está en comparar las dos tablas.

> **Ojo con el `n` de cada grupo.** Un promedio calculado sobre tres filas no es
> comparable con uno de doce mil, y es muy posible que tu
> `categoria_promedio_mas_alto` salga de un grupo minúsculo. Repórtalo como
> salga —ese es el campo que se revisa— y **escribe en tu README cuántas filas
> tenía ese grupo**.

### 5. Validar `email` con regex

Usa el patrón `^[^@\s]+@[^@\s]+\.[a-zA-Z]{2,}$` y repórtalo en `patron_usado`
tal cual.

Las reglas de conteo, que son las que fijan los números:

- se trabaja **solo sobre los valores no nulos**; `total_no_nulos` es ese
  denominador
- `validos` + `invalidos` = `total_no_nulos`
- `porcentaje_invalidos` se calcula sobre `total_no_nulos`, **no** sobre el total
  de filas
- `ejemplos_invalidos` son **5 correos sacados de tu dataset**, no inventados

> **Las celdas vacías no son correos inválidos**, son celdas vacías. La función
> de pandas que aplica un patrón a una columna devuelve nulo —no `False`— en las
> celdas vacías, así que si las cuentas como inválidas vas a inflar el número. Es
> la trampa 5 de la semana 9.

### 6. Validar `telefono` con regex

Lo mismo con el patrón `^\d{2}-\d{4}-\d{4}$`, que es el formato "oficial", y las
mismas reglas de conteo.

> **Aquí se valida el formato tal como viene, a propósito.** Ya sabes de la
> semana 9 que muchos de esos "inválidos" son recuperables —les sobra el `+52`,
> traen paréntesis o espacios— y que limpiando primero pasarían. Ese es el punto:
> el número que reportas aquí mide **qué tan mal está capturada la columna**, y
> en la P5 vas a reportar cuántos de ellos se pudieron salvar. La diferencia
> entre los dos números es el valor de la limpieza.

### 7. Comparar con la P2

Lee el archivo `practica2/resultados/analisis_python.json` que tú mismo
generaste, toma el promedio de `<numerica_1>` que reportaste ahí, y compáralo con
el que acabas de calcular con pandas.

Reporta los dos números, la `diferencia` (`p4_pandas - p2_python`) y una `nota`
**escrita por ti** explicando el resultado.

> **Lo más probable es que la diferencia sea 0.0**, porque las dos prácticas
> aplican el mismo criterio al mismo archivo. Si te sale 0.0, la nota lo dice y
> ya: es la confirmación de que pandas no cambió ningún número, solo la cantidad
> de código.
>
> **Y si NO te da 0.0, ese es el hallazgo más valioso de tu práctica**, porque
> una de las dos está mal. Las dos causas típicas: en la P2 filtraste los
> negativos (no se debía) o pandas te está leyendo la columna como texto. Busca
> cuál es y dilo en la nota.

> **Sobre la ruta:** desde `practica4/src/exploracion_pandas.py` hay que subir
> dos niveles hasta la raíz del repo y entrar a `practica2/resultados/`. Usa una
> ruta **relativa al archivo del script**, no a donde se te ocurrió pararte a
> correrlo, o va a funcionar en tu máquina y fallar en la revisión.

## Requisitos de código

- Definir al menos **3 funciones** con nombres descriptivos. Una práctica que es
  un solo bloque de 150 líneas no cumple.
- **Usar pandas** para toda la manipulación de datos
- Las validaciones con regex van con el **accessor `.str` sobre la columna**, no
  con un `for` que llame a `re.search` fila por fila
- Todos los valores numéricos del JSON **redondeados a 2 decimales**
- Los ejemplos de valores inválidos se **extraen del DataFrame**

## Sobre el material de las semanas 8, 9 y 10

Los tres notebooks traen todas las herramientas:

- **semana 8** — los patrones de correo y teléfono, y el catálogo de errores
- **semana 9** — `read_csv` con `sep`, `shape`, `isna`, `duplicated`, el accessor
  `.str` aplicado a una columna entera, y la tabla de diagnóstico completa
- **semana 10** — `groupby`, `idxmax` / `idxmin`, y `size` contra `count`

**Pero ninguno resuelve la práctica.** El ejercicio 16 de la semana 9 y el 12 de
la semana 10 son los dos pedazos grandes del entregable; si los hiciste, lo que
falta es armar el JSON con los nombres de campo de este enunciado y la
comparación con la P2.

## Requisitos de Git

Los mismos de P1, P2 y P3, y **se califican igual**:

- Al menos **3 commits** con mensajes descriptivos (no "update", no "asdf")
- Al menos **1 rama de trabajo** (por ejemplo `feature/pandas`) creada, trabajada
  y **mergeada a `main`**

> Si tu rama queda integrada por *fast-forward* (sin commit de merge) cuenta como
> cumplido; lo que no cuenta es no haber creado ninguna rama.

## Nombres de los entregables

Literales: **`exploracion_pandas.py`** en `practica4/src/` y
**`exploracion.json`** en `practica4/resultados/`. No `p4.py`, no `pandas.py`
—ese además te va a romper el `import pandas`—, no `resultados.json`.

La revisión del JSON es automática: busca esos nombres y los de los campos tal
como están escritos aquí.

Y el `requirements.txt` de la raíz debe incluir ya **`pandas`**.

---

## Referencia de columnas por tema

| Tema | `<categorica>` | `<numerica_1>` | `<numerica_2>` | `<texto>` |
|---|---|---|---|---|
| `ventas_online` | `producto` | `monto_venta` | `minutos_en_sitio` | `comentario_cliente` |
| `resenas_cursos` | `curso` | `calificacion` | `horas_dedicadas` | `observacion_curso` |
| `boletos_deportivos` | `equipo` | `precio_boleto` | `asistencia_partido` | `resumen_partido` |
| `citas_medicas` | `especialidad` | `tiempo_espera_min` | `edad_paciente` | `diagnostico_breve` |
| `reportes_transito` | `zona` | `duracion_incidente_min` | `vehiculos_afectados` | `descripcion_incidente` |
| `pedidos_domicilio` | `tipo_comida` | `monto_pedido` | `distancia_km` | `comentario_pedido` |
| `streaming_musical` | `genero_musical` | `reproducciones` | `calificacion_promedio` | `resena_cancion` |
| `tickets_soporte` | `categoria_problema` | `tiempo_resolucion_hrs` | `nivel_prioridad` | `descripcion_ticket` |
| `inspeccion_agricola` | `cultivo` | `puntaje_calidad` | `porcentaje_humedad` | `nota_calidad` |
| `reservaciones` | `destino` | `precio_noche` | `dias_anticipacion` | `comentario_hospedaje` |

---

## Política de entregas tardías

La práctica se califica sobre **100**.

- **−10 puntos por cada día natural de retraso** sobre la calificación obtenida.
- Máximo 5 días de retraso. A partir del sexto día la práctica vale **0**.
- Se califica el estado del repositorio **al cierre de la entrega**. Si corrigen
  algo después, cuenta como entrega tardía y aplica la penalización; solo se toma
  en cuenta si, ya con el descuento, el resultado les sigue conviniendo.

> **Sobre la fecha.** Esta práctica se anunció el 6-nov, pero su enunciado y el
> material de las semanas 9 y 10 se publicaron después, así que la entrega quedó
> el **mar 8-dic**. Es la última práctica obligatoria del curso: con la P3 cierra
> la **Evaluación 2**.

> **Y sobre las prácticas 5 y 6:** son **opcionales**, con entrega el **15-dic**,
> y están pensadas para quien quiera subir su Evaluación 3. Solo suman: si no las
> entregas, tu Evaluación 3 es tu presentación de proyecto. Sus enunciados están
> en `labs/P5/` y `labs/P6/`.

---

## Estructura del monorepo del curso

Todas las prácticas y el proyecto se entregan en un **único repositorio de
GitHub** con la siguiente estructura:

```
pcd-{tema}-{seed}/
├── .gitignore
├── README.md
├── requirements.txt
├── datos/
│   └── {tema}-ruido.csv
├── practica1/
│   ├── src/
│   └── resultados/
├── practica2/
│   ├── src/
│   └── resultados/
├── practica3/
│   ├── src/
│   └── resultados/
├── practica4/
│   ├── src/
│   └── resultados/
├── practica5/
│   ├── src/
│   └── resultados/
├── practica6/
│   ├── src/
│   └── resultados/
└── proyecto/
    ├── src/
    ├── resultados/
    └── datos/
```

**Notas:**
- El archivo `{tema}-ruido.csv` va en la carpeta `datos/` de la raíz, porque es
  compartido por las 6 prácticas. No lo dupliquen en cada carpeta de práctica.
- El `requirements.txt` es uno solo en la raíz y se va actualizando conforme
  avanzan. Desde esta práctica debe incluir `pandas`.
- El `README.md` debe incluir: nombres de los integrantes, tema asignado, seed, y
  una breve descripción de cada práctica.
- `.gitignore` debe incluir al menos: `__pycache__/`, `.venv/`, `*.pyc`,
  `*.egg-info/`
