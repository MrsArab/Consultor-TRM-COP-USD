# 🇨🇴 Consulta TRM Colombia

Aplicación web ligera para consultar la **Tasa Representativa del Mercado (TRM)** de Colombia de forma rápida, desde cualquier navegador moderno.

---

## Descripción

Este proyecto es una página HTML que permite consultar el valor actual e histórico de la TRM colombiana. No requiere instalación, servidor local ni dependencias externas más allá de un navegador con conexión a internet.

La aplicación consume los datos directamente desde la API pública del gobierno colombiano y los presenta en una interfaz simple, clara y responsive.

---

## Características

- Consulta del valor **actual** de la TRM.
- Consulta de la TRM por **fecha específica**.
- Visualización del **histórico** de la TRM en tabla.
- Gráfica opcional de la evolución de la TRM (si aplica).
- Interfaz responsive: funciona en escritorio, tablet y móvil.
- Sin instalación: se abre directamente en el navegador.

---

## Requisitos

- Un **navegador moderno** (Chrome, Edge, Firefox, Safari, Opera).
- **Conexión a internet** activa (los datos se obtienen en línea).
- No requiere instalación, ni servidor local, ni backend.

---

## Fuente de los datos

Los datos de la TRM se obtienen de la **API pública de Datos Abiertos Colombia**, publicada por la **Superintendencia Financiera de Colombia**:

- **Dataset:** Tasa Representativa del Mercado (TRM)
- **URL base:** `https://www.datos.gov.co/resource/32sa-8pi3.json`
- **Formato:** JSON
- **Autenticación:** No requiere token ni API key.

> La TRM es calculada y publicada oficialmente por la Superintendencia Financiera de Colombia con base en las operaciones del mercado cambiario.

---

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| **HTML5** | Estructura de la interfaz |
| **CSS3** | Estilos, diseño responsive y presentación |
| **JavaScript (Vanilla)** | Lógica de consulta, manejo de eventos y renderizado |
| **Fetch API** | Consumo de la API pública de datos abiertos |
| **Chart.js** *(opcional)* | Gráfica de la evolución histórica de la TRM |

No se utilizan frameworks pesados ni librerías innecesarias, manteniendo el proyecto liviano y fácil de mantener.

---

## Uso

1. Descarga o clona el archivo `index.html`.
2. Ábrelo con doble clic en cualquier navegador moderno.
3. La aplicación cargará automáticamente la TRM actual.
4. Usa el selector de fecha para consultar la TRM de un día específico.
5. Consulta el histórico en la tabla inferior.

> 💡 No necesitas instalar nada adicional. Solo abre el archivo y listo.

---

## Estructura del proyecto
trm-colombia/
├── index.html # Página principal
├── styles.css # Estilos (opcional, puede ir embebido)
├── app.js # Lógica de consulta y renderizado (opcional)
└── README.md # Este archivo


---

## ⚠️ Notas

- La disponibilidad de los datos depende del servicio de **Datos Abiertos Colombia**.
- Si la API no responde, la aplicación mostrará un mensaje de error controlado.
- Los datos son informativos y oficiales; para trámites legales o financieros, verifique siempre en la fuente oficial de la Superfinanciera.
- El proyecto **no almacena** datos del usuario ni requiere registro.

---

## Licencia

Uso libre para fines personales, educativos y profesionales. Los datos son de dominio público según la política de datos abiertos del Gobierno de Colombia.

---

## Proyecto desarrollado como herramienta de consulta rápida de la TRM colombiana.
