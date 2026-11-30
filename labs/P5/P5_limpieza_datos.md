# Práctica 5 — Limpieza integral del dataset *(opcional)*

**Programación para Ciencia de Datos**

**Enunciado publicado:** dom 29-nov · **Entrega:** lun 15-dic
**Temas:** Pandas (conversión, normalización, faltantes, outliers), Regex (corrección de formatos)

---

> ## Esta práctica es opcional
>
> **Solo suma, nunca resta.** Si no la entregas, tu **Evaluación 3** es tu
> presentación de proyecto y no pasa nada más. Si la entregas, cuenta únicamente
> si te sube el promedio de esa evaluación.
>
> Dicho eso, aquí está la razón para hacerla: es la práctica que produce el
> dataset limpio, y el dataset limpio es lo que hace que tu proyecto final tenga
> números defendibles. Si vas a presentar un análisis, esto es el trabajo que
> hay debajo.

## Contexto

En la P4 diagnosticaste tu dataset: cuántos huecos, cuántos duplicados, cuántos
correos rotos, cuántas categorías escritas de más. Ahora lo limpias de verdad.

El entregable son **dos** archivos: el `{tema}-limpio.csv`, que es el dataset
utilizable, y el `log_limpieza.json`, que es la **bitácora** de todo lo que le
hiciste. El segundo importa tanto como el primero: un dataset limpio sin
constancia de qué se le cambió no se puede defender, porque nadie puede saber si
el promedio bajó porque limpiaste bien o porque borraste media tabla.

> **Sobre cómo está escrito este enunciado.** Igual que la P3 y la P4: aquí está
> **qué** debe producir tu programa y **con qué reglas**. Las herramientas están
> en el notebook de la semana 10, completo.

## Archivo de entrada

`datos/{tema}-ruido.csv`, separado por `|`, con las ~103,000 filas. **El archivo
de entrada no se modifica nunca**: se lee y se escribe uno nuevo.

## Entregable

```
pcd-{tema}-{seed}/
└── practica5/
    ├── src/
    │   └── limpieza.py
    └── resultados/
        ├── {tema}-limpio.csv
        └── log_limpieza.json
```

## Salida esperada: `{tema}-limpio.csv`

Las mismas 9 columnas más una nueva, donde:

- las fechas están en **`YYYY-MM-DD HH:MM:SS`**, como texto
- los teléfonos están en **`XX-XXXX-XXXX`**, o vacíos si no se pudieron recuperar
- la columna categórica tiene **un solo valor por categoría** —sin variantes de
  mayúsculas ni espacios sobrantes
- no hay filas duplicadas
- los valores faltantes están tratados según tu estrategia, documentada
- los valores con el punto decimal recorrido están corregidos, y los outliers
  eliminados
- hay una columna nueva **`email_valido`** con `True`/`False`

> **El separador de salida es la coma**, el estándar de `to_csv`, y va **sin
> índice** (`index=False`). El `|` era del archivo de entrada; pandas pone
> comillas solo en los campos que traen comas, así que el CSV sale válido.
>
> Sin `index=False`, al volver a leer el archivo aparece una columna
> `Unnamed: 0` que no era parte de tus datos. Es el error más común al entregar
> un CSV.

> **Los correos NO se corrigen, se marcan.** Un correo mal escrito no se puede
> adivinar; un teléfono al que le sobra el `+52`, sí. Esa es la diferencia entre
> *inválido* y *mal escrito pero recuperable* de la semana 9, y aquí se aplica.

## Salida esperada: `log_limpieza.json`

Nombres de campo **literales**. Los números son de ejemplo.

```json
{
  "archivo_entrada": "{tema}-ruido.csv",
  "archivo_salida": "{tema}-limpio.csv",
  "pareja": "{nombres de los dos integrantes}",
  "seed": 3,

  "filas_entrada": 103000,
  "filas_salida": 92055,

  "duplicados": {
    "n_eliminados": 3000
  },

  "valores_faltantes": {
    "estrategia": "{tu estrategia, en una frase}",
    "filas_eliminadas_por_nulos": 1200,
    "valores_imputados_numerica_1": 3800,
    "valores_imputados_numerica_2": 3900,
    "valores_imputados_categorica": 3700
  },

  "formatos_fecha": {
    "n_fechas_corregidas": 9800,
    "formato_destino": "YYYY-MM-DD HH:MM:SS",
    "formatos_encontrados": ["DD/MM/YYYY HH:MM", "MM-DD-YYYY", "DD de mes de YYYY",
                             "YYYYMMDD", "DD-MM-YY HH:MM:SS"]
  },

  "formatos_telefono": {
    "n_telefonos_corregidos": 9500,
    "formato_destino": "XX-XXXX-XXXX",
    "formatos_encontrados": ["solo digitos", "con espacios", "+52 prefijo",
                             "(XX) XXXX-XXXX", "truncado"]
  },

  "emails": {
    "n_emails_invalidos_marcados": 7882,
    "columna_agregada": "email_valido"
  },

  "categorica": {
    "columna": "{col_categorica}",
    "n_valores_estandarizados": 5800,
    "problemas_corregidos": ["MAYUSCULAS", "minusculas", "espacios extra"]
  },

  "outliers": {
    "estrategia": "eliminar valores fuera de +-3 desviaciones estandar despues de corregir puntos decimales",
    "numerica_1": {
      "n_puntos_decimales_corregidos": 4900,
      "n_outliers_eliminados": 3800
    },
    "numerica_2": {
      "n_puntos_decimales_corregidos": 4850,
      "n_outliers_eliminados": 3750
    }
  },

  "agrupacion_datos_limpios": {
    "promedio_numerica_1_por_categoria": {
      "Laptop": 1840.12,
      "Mouse": 1910.34
    },
    "categoria_promedio_mas_alto": {"valor": "Mouse", "promedio": 1910.34},
    "categoria_promedio_mas_bajo": {"valor": "Laptop", "promedio": 1840.12}
  }
}
```

## Instrucciones: los ocho pasos, en este orden

**El orden no es intercambiable.** Cada paso cambia los números que ve el
siguiente, y así están contados los números de la solución.

### 1. Eliminar duplicados

Filas idénticas en todas las columnas. Registra cuántas se fueron.

### 2. Estandarizar la categórica

Quita los espacios sobrantes y unifica mayúsculas y minúsculas, de modo que cada
categoría real quede con **un solo** valor escrito.

`n_valores_estandarizados` es cuántas **celdas cambiaron de contenido**.

> **Cuenta solo las celdas que tenían valor.** En pandas `NaN != NaN` da `True`,
> así que si comparas la columna antes y después sin excluir los nulos vas a
> reportar miles de correcciones que nunca hiciste.

> **Verificación:** después de este paso, el número de categorías distintas tiene
> que ser el número de categorías reales de tu tema. Si te quedan 12 donde
> esperabas 8, algo no colapsó.

### 3. Corregir los formatos de fecha

Deja `timestamp` en `YYYY-MM-DD HH:MM:SS`. `n_fechas_corregidas` es cuántos
valores quedaron distintos de como entraron.

> **Tres advertencias, y las tres cuestan filas:**
>
> 1. **Convertir una columna con varios formatos sin decírselo a pandas infiere
>    un solo formato y manda el resto a `NaT`**, en silencio. En el ejemplo de la
>    semana 10 eso tiró 6 de 7 valores. Es `format="mixed"`.
> 2. **`pd.to_datetime` no sabe español.** `"15 de septiembre de 2023"` sale
>    `NaT` sin error. Hay que detectar ese patrón con regex y traducir el mes con
>    un diccionario **antes** de convertir.
> 3. **Cuenta los `NaT` que produjo tu conversión.** Con `errors="coerce"` cada
>    fallo es un hueco nuevo que tú creaste, y si no lo cuentas no te enteras.

### 4. Corregir los formatos de teléfono

Extrae los dígitos y reconstruye el formato `XX-XXXX-XXXX`:

- si hay **más de 10** dígitos (por ejemplo por el `+52`), toma los **últimos
  10** — no lo descartes
- si hay **menos de 10**, déjalo **vacío**: es un número truncado, no recuperable
- `n_telefonos_corregidos` es cuántos quedaron distintos de como entraron

### 5. Marcar los correos

Agrega la columna `email_valido` con `True`/`False` según el patrón
`^[^@\s]+@[^@\s]+\.[a-zA-Z]{2,}$`. No corrijas ningún correo.

`n_emails_invalidos_marcados` son los **no nulos que fallan el patrón**, el mismo
criterio de la P4.

> **Y este número tiene que salir algo MENOR que el `invalidos` de tu P4**, no
> igual: allá contaste sobre las 103,000 filas originales y aquí ya quitaste los
> duplicados en el paso 1. La diferencia debería ser más o menos la misma
> proporción que tus duplicados —alrededor del 3%—. Si te sale **idéntico** al de
> la P4, probablemente marcaste los correos antes de deduplicar; si sale mucho
> más chico, estás contando los vacíos como válidos en algún lado.

### 6. Corregir el punto decimal recorrido

En cada columna numérica, los valores por encima de **`media + 5 × desviación`**
se consideran capturados con el punto una posición a la derecha: divídelos entre
10 y redondea a 2 decimales.

> **El redondeo no es cosmético.** `69255.99999999999` es lo que sale de dividir
> en punto flotante, y ese número se va tal cual al CSV.

### 7. Eliminar outliers

Ya corregidos los decimales, elimina las filas cuyo valor caiga fuera de
**±3 desviaciones estándar** de su columna.

> **Este paso va después del 6 y es el que más se equivoca.** Si eliminas
> outliers primero, los valores con el punto recorrido se van a la basura —y eran
> datos buenos escritos con un error de captura.

> **Y ojo con cuál desviación.** `Series.std()` de pandas es la **muestral**
> (divide entre `n−1`); `np.std()` es la poblacional (entre `n`). En la P3 se
> pidió la poblacional; aquí los límites se calculan con el `std()` de pandas,
> o sea la muestral.

### 8. Tratar los valores faltantes

Al final, con las columnas ya sin valores imposibles. La estrategia de
referencia, que es la que produce los números de la solución:

- **eliminar** las filas con más de 3 columnas vacías
- **imputar la mediana** en las dos numéricas
- **imputar la moda** en la categórica

Escribe tu estrategia en el campo `estrategia`, en una frase.

> **Mediana y no media**, porque un solo valor absurdo arrastra la media a un
> número que no se parece a ningún dato real. Y la moda devuelve una `Series`
> —puede haber empate—, así que hay que tomar su primer elemento, revisando
> antes que no esté vacía.

### 9. Agrupar sobre los datos ya limpios

El mismo `groupby` de la P4, ahora sobre el dataset limpio: promedio de
`<numerica_1>` por `<categorica>`, con la categoría más alta y la más baja.

> **Compáralo con el de tu P4 y escribe la comparación en tu README.** Es el
> resultado más interesante de esta práctica: con las categorías ya colapsadas y
> sin los valores absurdos, el ranking casi siempre cambia. Esa diferencia es la
> medida de cuánto valía la pena limpiar.

## Verificaciones antes de entregar

Cuatro, y las cuatro son rápidas:

1. **Las cuentas cuadran:** `filas_entrada` menos todo lo que eliminaste
   (duplicados + outliers + filas por nulos) tiene que dar `filas_salida`. Si no
   da, tu pipeline está tirando filas que no registraste.
2. **El CSV se puede volver a leer** con `pd.read_csv()` y tiene las filas y
   columnas que dice tu bitácora —y **no** tiene una columna `Unnamed: 0`.
3. **Ninguna columna numérica quedó como texto.**
4. **El número de categorías** después de normalizar es el de tu tema.

## Requisitos de código

- Definir al menos **5 funciones** con nombres descriptivos: una por paso es la
  forma natural, y es como está escrita la solución de referencia
- El script debe ser **reproducible**: correrlo dos veces produce los mismos
  archivos
- Todos los valores numéricos del JSON **redondeados a 2 decimales**
- Uso de clases es **opcional**

## Sobre el material de la semana 10

El notebook `presentations/week10/` es esta práctica, paso por paso: la sesión 1
trae la conversión, la normalización y `drop_duplicates`; la sesión 2, las fechas
en español y los faltantes; la sesión 3, los outliers, el punto decimal, la tabla
del orden de operaciones y la bitácora.

**Pero los ejemplos van sobre 24 filas**, y ahí varios criterios estadísticos no
alcanzan a disparar —el propio notebook lo muestra. Tu práctica va sobre las
103,000, donde sí funcionan. El **ejercicio 16** de ese notebook es exactamente
este entregable.

## Requisitos de Git

Los mismos de las prácticas anteriores:

- Al menos **3 commits** con mensajes descriptivos
- Al menos **1 rama de trabajo** creada, trabajada y **mergeada a `main`**

> **Y una regla extra en esta práctica:** el `{tema}-limpio.csv` **sí** se
> commitea, aunque sea grande, porque es el insumo de la P6 y del proyecto. Lo
> que no se commitea es el `.venv/`.

## Nombres de los entregables

Literales: **`limpieza.py`** en `practica5/src/`, y **`{tema}-limpio.csv`** y
**`log_limpieza.json`** en `practica5/resultados/`. El `{tema}` es el de tu
equipo, con guiones bajos igual que en la tabla de abajo.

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
- La práctica se califica sobre **100** con la misma rúbrica de las anteriores.
- **Solo suma.** Cuenta en tu Evaluación 3 únicamente si te sube el promedio; si
  no la entregas, tu Evaluación 3 es tu presentación de proyecto.
- Se puede entregar **esta sola, la P6 sola, o las dos**. Si vas a hacer solo
  una, haz esta: la P6 necesita el `{tema}-limpio.csv` que sale de aquí.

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
- El `requirements.txt` de la raíz debe incluir `pandas`.
- El `README.md` debe incluir, además de lo de siempre, **las decisiones de esta
  práctica**: qué criterio usaste para los nulos, para los outliers y para las
  fechas ambiguas, y a cuántas filas afectó cada uno.
