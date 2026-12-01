# SostenIA

Sostenibilidad estética: capacidad tisular (TAC = BTQ + CAB) calculada por código. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/sostenia/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24730940.svg)](https://doi.org/10.5281/zenodo.24730940)

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

- Valora la **calidad tisular basal (BTQ, 2–6)**: calidad estructural y soporte anatómico (Tablas 1–3 del marco), con un módulo de ecografía cutánea complementaria que se registra pero no puntúa.
- Valora la **carga estética acumulada (CAB, 0–28)** en pacientes tratados: número de procedimientos (suma de sesiones), categorías de tratamiento (cada una puntúa una vez), intervalo y sobrecarga visible (Tablas 4–8).
- Calcula el **TAC = BTQ + CAB (2–34)** y su clasificación (Tabla 9). Todo el cálculo lo hace código determinista (`src/tac.js`), probado con más de 2.000 combinaciones.
- Muestra los **avisos que el número solo no enseña**: grado III en cualquier dominio del BTQ; paciente sin tratamientos con BTQ desfavorable (el TAC caería en «favorable»); BTQ desfavorable oculto por un TAC favorable; suelo del CAB cuando hay sobrecarga visible; totales iguales con combinaciones distintas; incoherencias de registro.
- **Extracción del historial con IA (opcional):** a partir de notas en texto libre propone tratamientos, categoría, sesiones, fecha, hallazgos de sobrecarga y grados BTQ, cada uno con cita literal. El código comprueba la cita, que el número de sesiones y el año aparezcan en ella y que la categoría cuadre con el nombre del tratamiento; lo no verificado no se aplica salvo que el clínico lo marque.
- **Borrador de plan sostenible con IA (opcional):** recibe solo la valoración ya calculada; el código señala cifras que no coinciden con las calculadas y términos que el marco no permite afirmar (contraindicado, seguro, garantizado, validado). El clínico puede editarlo.
- Descarga en **Word** (sin conexión), **CSV** (una fila por valoración, útil para agregar casos) y **JSON** (reabrible).

## Cómo se usa la IA

Con la propia clave de OpenAI, Google Gemini o Anthropic Claude. La clave se guarda solo en el navegador. No hace falta servidor.

## Privacidad

Todo (valoración, código del paciente, notas) se guarda solo en el navegador (IndexedDB). Sin clave, nada sale del ordenador. Con los botones de IA salen: las notas, con correos, DNI/NIE, teléfonos y el código del paciente enmascarados; o, para el plan, solo las puntuaciones, categorías y avisos (sin código ni notas). Antes del primer envío de cada sesión se enseña una muestra de lo que sale y se pide confirmación. Son datos de salud: no se deben pegar nombres ni otros identificadores que el enmascarado automático no detecta.

## Límites

- El marco TAC es una **propuesta conceptual preliminar**: sus pesos y umbrales requieren consenso de expertos, estudios de fiabilidad entre observadores y validación prospectiva. La app no predice complicaciones ni indica o contraindica tratamientos.
- La regla del **intervalo entre tratamientos** no está definida en el marco; la app sugiere la mediana de meses entre fechas registradas (o, con una sola fecha, los meses desde ella) como supuesto declarado. Decide el clínico.
- La comprobación del borrador de plan detecta cifras erróneas que siguen a «BTQ», «CAB» o «TAC» y cifras > 12 ausentes de la valoración; no detecta todos los errores de razonamiento clínico.
- No se ha probado con una clave real de IA: las pruebas usan respuestas simuladas de los tres proveedores.
- Las traducciones al inglés y portugués de las tablas son nuestras (el inglés reproduce el texto de las tablas del manuscrito).

## Pruebas

`node tests/logic_test.js` (lógica del marco) y `python3 tests/smoke_test.py` (interfaz con IA simulada, idiomas, descargas, móvil).

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche) y Elena Caride Miana (Dra. Caride Medicina Estética & Antiaging).

Basada en el marco Tissue Aesthetic Capacity (TAC = BTQ + CAB) para la sostenibilidad estética, propuesto en un manuscrito en preparación. Umbrales preliminares, pendientes de consenso de expertos y validación.

ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573) · Elena Caride Miana [0000-0002-7620-4857](https://orcid.org/0000-0002-7620-4857)

## Cómo citar

Borrás Rocher, F. y Caride Miana, E. (2026). *SostenIA* (v1.0.0) [Software]. DOI: [10.5281/zenodo.24730940](https://doi.org/10.5281/zenodo.24730940)

## Licencia

MIT. Véase [LICENSE](LICENSE).
