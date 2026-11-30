# Práctica 6 — Análisis exploratorio y visualización con Matplotlib *(opcional)*

**Programación para Ciencia de Datos**

**Enunciado publicado:** dom 29-nov · **Entrega:** lun 15-dic
**Temas:** EDA, estadística descriptiva, Matplotlib

---

> ## Esta práctica es opcional
>
> **Solo suma, nunca resta.** Si no la entregas, tu **Evaluación 3** es tu
> presentación de proyecto. Si la entregas, cuenta únicamente si te sube el
> promedio de esa evaluación.
>
> Y es la que más se parece a tu proyecto final: las cuatro figuras y los
> hallazgos que salgan de aquí son material que puedes usar tal cual en tu
> presentación.

> **Necesita el `{tema}-limpio.csv` de la P5.** Si no vas a hacer la P5, de
> todos modos vas a tener que limpiar el dataset para que esta práctica dé
> números con sentido —así que si solo vas a hacer una de las dos, haz la P5.

## Contexto

Tienes el dataset limpio. Esta práctica contesta la última pregunta: **qué dice**.

Son dos mitades. La primera son los números —la distribución de cada columna, su
sesgo, sus outliers, la correlación entre las dos numéricas y cómo cambia todo
con el tiempo—, y van en un JSON. La segunda son cuatro gráficas, porque hay
cosas que un número no puede comunicar y una figura sí.

> **Sobre cómo está escrito este enunciado.** Igual que las anteriores: qué
> entregar y con qué reglas. Las herramientas están en los notebooks de las
> semanas 11 y 12.

## Archivo de entrada

`practica5/resultados/{tema}-limpio.csv`, el que generó tu P5. Separado por
coma, con `timestamp` ya en `YYYY-MM-DD HH:MM:SS`.

> **Sobre la ruta:** desde `practica6/src/eda_matplotlib.py` hay que subir dos
> niveles y entrar a `practica5/resultados/`. Ruta **relativa al archivo del
> script**, no a donde te pares a correrlo.

## Entregable

```
pcd-{tema}-{seed}/
└── practica6/
    ├── src/
    │   └── eda_matplotlib.py
    └── resultados/
        ├── eda_estadisticas.json
        ├── fig1_histograma.png
        ├── fig2_boxplot.png
        ├── fig3_tendencia.png
        └── fig4_correlacion.png
```

## Salida esperada: `eda_estadisticas.json`

Nombres de campo **literales**. Los números son de ejemplo.

```json
{
  "archivo": "{tema}-limpio.csv",
  "pareja": "{nombres de los dos integrantes}",
  "seed": 3,
  "n_filas": 92055,

  "estadisticas_numerica_1": {
    "columna": "{col_numerica_1}",
    "media": 1184.13,
    "desviacion_estandar": 1192.24,
    "minimo": -5847.3,
    "percentil_25": 861.33,
    "mediana": 1018.48,
    "percentil_75": 1180.73,
    "maximo": 9355.8,
    "sesgo": 5.09
  },

  "estadisticas_numerica_2": {
    "columna": "{col_numerica_2}",
    "media": 14.01,
    "desviacion_estandar": 14.63,
    "minimo": -78.0,
    "percentil_25": 8.7,
    "mediana": 12.1,
    "percentil_75": 15.5,
    "maximo": 117.0,
    "sesgo": 4.49
  },

  "outliers_iqr": {
    "numerica_1": {
      "Q1": 861.33, "Q3": 1180.73, "IQR": 319.4,
      "limite_inferior": 382.23, "limite_superior": 1659.83,
      "n_outliers": 4390, "porcentaje": 4.77
    },
    "numerica_2": {
      "Q1": 8.7, "Q3": 15.5, "IQR": 6.8,
      "limite_inferior": -1.5, "limite_superior": 25.7,
      "n_outliers": 4584, "porcentaje": 4.98
    }
  },

  "correlacion": {
    "columnas": ["{col_numerica_1}", "{col_numerica_2}"],
    "coeficiente_pearson": 0.54,
    "interpretacion": "moderada positiva"
  },

  "tendencia_temporal": {
    "promedio_por_mes": {"1": 1180.0, "2": 1192.5, "...": "..."},
    "mes_pico": 7,
    "promedio_por_dia_semana": {"lunes": 1184.0, "martes": 1178.0, "...": "..."},
    "dia_pico": "sabado",
    "promedio_por_hora": {"0": 1170.0, "1": 1165.0, "...": "..."},
    "hora_pico": 20
  },

  "variables_derivadas": {
    "hora_extraida_de": "timestamp",
    "dia_semana_extraido_de": "timestamp",
    "mes_extraido_de": "timestamp",
    "longitud_texto_de": "{col_texto}"
  }
}
```

## Instrucciones

### 1. Leer y generar las variables derivadas

Lee el CSV limpio y convierte `timestamp` a fecha. De ahí salen **tres** columnas
nuevas —mes, día de la semana y hora— y una cuarta de la columna de texto: su
**longitud en caracteres**.

> **Verifica los rangos:** mes 1–12, día 0–6, hora 0–23. Si alguno se sale, tu
> P5 dejó fechas mal parseadas y todo lo temporal de esta práctica va a salir
> mal.

> **El día de la semana es 0 = lunes y 6 = domingo** en pandas, no 1 = domingo.
> Compruébalo con una fecha que conozcas antes de reportar un `dia_pico`.

> **Los días van en español y sin acentos** en el JSON: `lunes`, `martes`,
> `miercoles`, `jueves`, `viernes`, `sabado`, `domingo`. La función de pandas que
> da el nombre del día lo devuelve en inglés (`Monday`), así que hay que
> traducirlo con un diccionario. Es lo que se revisa, tal cual.

### 2. Estadística descriptiva de las dos numéricas

Los ocho números de siempre —`media`, `desviacion_estandar`, `minimo`,
`percentil_25`, `mediana`, `percentil_75`, `maximo`— más el **`sesgo`**, que es
nuevo.

> **Lee la media contra la mediana antes de seguir.** Si están lejos, tu columna
> está sesgada y la media no es un valor típico. Ese es el primer hallazgo de tu
> README.

### 3. Outliers por IQR

Para cada numérica: `Q1`, `Q3`, `IQR = Q3 − Q1`, los límites
`Q1 − 1.5 × IQR` y `Q3 + 1.5 × IQR`, el conteo de valores fuera y su porcentaje.

> **Es un método distinto al de la P3 y da otro número**, y eso es el punto: el
> IQR se apoya en los cuartiles, que no se mueven porque un valor sea enorme, así
> que no se deja inflar por las colas como el de ±3σ.

> **Si tu porcentaje sale alto —arriba del 5%—, no está mal.** Casi siempre
> significa que tu columna es una **mezcla**: los valores se agrupan por
> categoría en niveles distintos, y un rango "normal" calculado sobre todas
> juntas no es normal para ninguna. Repórtalo como salga, y di eso en tu README.
> La `fig2` te lo va a mostrar.

### 4. Correlación de Pearson

Entre tus dos numéricas, con su `interpretacion`: `|r| < 0.3` débil, `0.3 – 0.7`
moderada, `> 0.7` fuerte, más el signo (positiva o negativa).

> **Y una advertencia que vale la práctica entera:** antes de escribir qué
> significa tu coeficiente, calcula también la correlación **dentro de cada
> categoría** de tu `<categorica>`. Si la global es alta y las de grupo son
> cercanas a cero, tu correlación no mide la relación entre las dos variables:
> mide que las categorías están en niveles distintos. No se pide en el JSON, pero
> es lo que tiene que decir tu interpretación, y la `fig4` coloreada por
> categoría lo enseña de un vistazo.

### 5. Tendencia temporal

El promedio de `<numerica_1>` por mes, por día de la semana y por hora, más el
`mes_pico`, el `dia_pico` y la `hora_pico` —los del **promedio**, que es lo que
pide el JSON.

> **Calcula también el conteo de cada grupo**, aunque no vaya en el JSON. Un
> promedio alto sobre pocas filas es ruido, y es muy probable que tu pico de
> promedio caiga en un grupo chico mientras el de volumen cae en otro lado. Las
> dos cosas son ciertas y contestan preguntas distintas: en tu README va cuál
> usaste y por qué.

### 6. Las cuatro gráficas

| Archivo | Qué lleva |
|---|---|
| `fig1_histograma.png` | histograma de `<numerica_1>` con una **línea vertical en la media** |
| `fig2_boxplot.png` | boxplot de `<numerica_1>` **por `<categorica>`**: una caja por categoría |
| `fig3_tendencia.png` | línea del promedio de `<numerica_1>` **por mes**, más una segunda línea o panel con el promedio **por hora** |
| `fig4_correlacion.png` | scatter de `<numerica_2>` (x) contra `<numerica_1>` (y), con el **coeficiente en el título** |

Las cuatro, sin excepción:

- **título** que diga qué se está viendo
- **los dos ejes etiquetados**, con unidades
- `figsize=(10, 6)` como mínimo
- guardadas con `dpi=150` y `bbox_inches="tight"`

> **Si tu `<categorica>` tiene muchos valores**, quédate con las 10 de mayor
> volumen en la `fig2` y dilo en el título. Treinta cajas no se leen.

> **Ordena las cajas por mediana.** Un boxplot en orden alfabético obliga a
> comparar de memoria; ordenado, el patrón se lee de izquierda a derecha.

> **En el scatter usa `alpha` bajo y puntos chicos.** Con 90,000 puntos opacos el
> centro se vuelve una mancha y se pierde justo lo que importa: dónde se
> acumulan.

## Verificaciones antes de entregar

1. **Las cuatro figuras existen y pesan más de 20 KB.** Una figura vacía pesa
   poquito, y la causa número uno es haber llamado a `plt.show()` **antes** de
   guardar.
2. **Vuelve a abrirlas** (`plt.imread`) y míralas: que no tengan el título
   cortado ni las etiquetas encimadas.
3. **El JSON se vuelve a leer** con `json.load()` y todos sus números están
   redondeados a 2 decimales.
4. **`n_filas` coincide** con las filas de tu CSV limpio y con el `filas_salida`
   de tu `log_limpieza.json` de la P5.

## Requisitos de código

- Definir al menos **4 funciones** con nombres descriptivos
- **Matplotlib** para todas las gráficas —**no Seaborn**, que es de la semana 13
- Las figuras se generan **ejecutando el script**, sin intervención manual
- El script **guarda**, no muestra: nada de `plt.show()` en la entrega
- Todos los valores numéricos del JSON **redondeados a 2 decimales**

> **El `TypeError: Object of type int64 is not JSON serializable`** es el mismo
> de la P3: los tipos de NumPy y pandas no son serializables. Conviértelos con
> `int()` o `float()` al construir el diccionario.

## Sobre el material de las semanas 11 y 12

- **semana 11** — `describe`, `quantile`, `skew`, el IQR, Pearson contra
  Spearman, las variables derivadas con `.dt`, y cómo se escribe un hallazgo.
  Su **ejercicio 16** es el JSON de esta práctica.
- **semana 12** — `fig, ax = plt.subplots()`, los seis elementos obligatorios,
  las cuatro gráficas una por una, `savefig`, y las tres formas de hacer que una
  figura diga lo que no es. Su **ejercicio 16** son las cuatro figuras, y la
  función `graficar_todo()` de la sesión 3 es el esqueleto.

Los dos notebooks trabajan sobre un archivo de ejemplo de 1,800 filas que viene
junto a ellos, no sobre tu dataset. Adaptarlo es tuyo —y la función de la semana
12 ya recibe los nombres de columna como argumentos justo para eso.

## Requisitos de Git

- Al menos **3 commits** con mensajes descriptivos
- Al menos **1 rama de trabajo** creada, trabajada y **mergeada a `main`**
- Los cuatro PNG **sí** se commitean

## Nombres de los entregables

Literales: **`eda_matplotlib.py`** en `practica6/src/`, y
**`eda_estadisticas.json`**, **`fig1_histograma.png`**, **`fig2_boxplot.png`**,
**`fig3_tendencia.png`** y **`fig4_correlacion.png`** en `practica6/resultados/`.

Y el `requirements.txt` de la raíz debe incluir ya **`matplotlib`**.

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

## Entrega y calificación

- **Entrega: lun 15-dic.** No hay entregas tardías: es el cierre del curso.
- Se califica sobre **100**: la mitad el JSON, la mitad las figuras.
- **Solo suma.** Cuenta en tu Evaluación 3 únicamente si te sube el promedio.
- En tu **README** van, además de lo de siempre, **tres hallazgos** escritos: el
  número con su total, la comparación que le da escala, y ninguna causa
  inventada. Uno de los tres puede perfectamente ser un "no encontré diferencia".

---

## Estructura del monorepo del curso

```
pcd-{tema}-{seed}/
├── .gitignore
├── README.md
├── requirements.txt
├── datos/
│   └── {tema}-ruido.csv
├── practica1/ .. practica6/
│   ├── src/
│   └── resultados/
└── proyecto/
    ├── src/
    ├── resultados/
    └── datos/
```

**Notas:**
- El `requirements.txt` de la raíz debe incluir `pandas` y `matplotlib`.
- `.gitignore` debe incluir al menos: `__pycache__/`, `.venv/`, `*.pyc`,
  `*.egg-info/` — y **no** debe excluir `*.png`, o tus figuras no van a llegar.
