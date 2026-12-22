# Soy Dueño de mi Máquina: entrenamiento TrakSYS + Pilar AM

Toda la app vive en **index.html**, más la carpeta **img/** (láminas y fotos). Sube los dos tal cual.

## Las 4 ligas (misma página, distinto parámetro)

| Quién | Liga | Dónde se abre |
|---|---|---|
| Participantes | `.../index.html` (es la que lleva el QR) | Su celular |
| Proyector | `.../index.html?m=proyector` | La laptop, en pantalla completa (tecla **F**) |
| Control remoto | `.../index.html?m=control` | Tu celular (PIN) |
| Avance | `.../index.html?m=admin` | Otro dispositivo, opcional (PIN). También es la pestaña "Avance" del control |

PIN inicial: **2026**. Se cambia en la constante `PIN`.

## Agenda (ya viene en este orden en el Guion del control)

| Hora | En pantalla |
|---|---|
| 07:00 | Bienvenida + QR → **¿Quién es quién?** (integración) |
| 07:20 | Láminas de Fundamentos AM |
| 08:00 | **¿Básica o no básica?** + 🧱 **JENGA TIME** (AM) |
| 08:20 | Láminas de LIL → pausa "Ejercicio práctico" → 🧱 **JENGA TIME** (LIL) |
| 09:00 | Láminas de Tarjeteo → **Caza de anomalías** → instalar Hodeia → 🧱 **JENGA TIME** (Tarjeteo) |
| 09:30 | Láminas de TrakSYS → **Tu turno en TrakSYS** → estado de las máquinas → 🧱 **JENGA TIME** (TrakSYS) |
| 10:00–13:30 | Pantallas de pausa: comida, dinámica y ejercicio en piso, explicación |
| 14:00 | **Reconocimientos** → resultados (Jenga + puntos) → compromiso → certificado |

## ¿Quién es quién? (integración)

- Al registrarse, cada quien se toma una selfie (opcional) y escribe **2 verdades y 1 mentira**.
- En cada ronda salen en pantalla las frases de una persona. Los demás votan en su celular quién es (+300 pts) y cuál es la mentira (+200 pts). La persona en turno gana 100 pts por cada compañero que engañó.
- En el control, el botón grande dice **Revelar ▶** y después **Siguiente persona ▶**. Al terminar con todos, avanza al siguiente paso.

## 🧱 JENGA TIME (2 Jengas físicos)

- **Equipos = líneas**: Botellas 1 contra Botellas 2, según lo que eligió cada quien al registrarse.
- Cada JENGA TIME tiene 4 preguntas que se alternan entre equipos. Solo el equipo en turno vota en su celular, y la respuesta del equipo es la opción más votada.
- Si el equipo acierta, **el equipo contrario quita una pieza** de su Jenga. En la pantalla aparece qué componente de su línea perdió (por ejemplo "Boquillas de llenado · Llenadora") y se ve el hueco en la torre.
- Si contestan en voz alta, en el control usa **✔ Correcta / ✖ Incorrecta** para ajustar el resultado.
- Si se cae una torre, presiona **💥 Se cayó Botellas X**: en la pantalla sale "¡PARO DE LÍNEA!" y la caída se suma al marcador.
- Al final gana el Jenga el equipo con menos caídas; si empatan, el que hizo quitar más piezas.
- Las preguntas están en `JENGA_PREGUNTAS` y las piezas en `PIEZAS`. El número de preguntas por equipo en cada ronda se cambia en `JENGA_POR_EQUIPO`.

## Cierre

- **Reconocimientos**: cada quien vota por un compañero en 🦅 Ojo de águila, 🛠️ Dueño ejemplar y 🤝 Mejor compañero. Las categorías se editan en `RECONOCIMIENTOS`.
- Después vienen los resultados finales, el muro de compromisos y el certificado en el celular.

## Puesta en marcha (todo desde el navegador)

1. **Firebase:** en tu consola de Firebase, entra a *Realtime Database* y crea la base si no existe.
   En la pestaña *Reglas*, pega lo siguiente y publícalo:
   ```json
   {
     "rules": {
       "duenos_maquina": { ".read": true, ".write": true }
     }
   }
   ```
2. En *Configuración del proyecto → Tus apps → Web*, copia el objeto `firebaseConfig`.
3. Abre `index.html` y pega ese objeto en `const FIREBASE_CONFIG = null;` (al inicio del bloque *CONFIGURACIÓN*).
   Si lo dejas en `null`, la app corre en **modo demo**: solo funciona entre pestañas de una misma computadora. Sirve para ensayar.
4. Sube `index.html` y la carpeta `img/` a tu repositorio de GitHub Pages, o a Firebase Hosting con GitHub Actions como en Reto Digital.
5. Prueba con datos móviles (Wi-Fi apagado) que la liga pública abra en tu celular.

## El día del entrenamiento

1. En la laptop abre `?m=proyector` y presiona **F**.
2. En tu celular abre `?m=control` y escribe el PIN. Con **Siguiente ▶** avanzas por láminas y dinámicas. La pestaña **Guion** sirve para saltar a cualquier paso.
3. Las dinámicas cierran el tiempo solas cuando ya contestaron todos. También puedes cerrarlo con **⏹ Cerrar tiempo ya**.
4. Al final, en **Avance**, usa **Descargar CSV** para quedarte con los puntajes y compromisos de cada persona (sirve para el coaching de LIL).
5. Entre una sesión y otra usa **Reiniciar juego**, que conserva a los registrados, o **Borrar todo**.

## Qué revisar antes de usarlo en vivo

- **Reason Codes** (`REASON_TREE`): el árbol de 3 niveles es de ejemplo. Ajústalo a los códigos reales de TrakSYS para Botellas.
- **Tipos de tag** (`TIPOS_TAG`) y **líneas de Hodeia** (`LINEAS_HODEIA`): solo vi "AM: Falta de condiciones…" en el manual. Confirma la lista real.
- **Máquinas** (`MAQUINAS`): son las 8 de las rutinas LIL (Packfeeder → Case Packer). Confirma que Botellas 1 y 2 tienen las mismas.
- **Datos de la orden** en la situación 2 (orden, material, lote): son de ejemplo.
- Las reglas de Firebase de arriba son abiertas. Están bien para una sesión de entrenamiento; después del evento, vuelve a cerrarlas.
- El PIN solo protege el acceso desde la interfaz: quien vea el código de la página puede leerlo.

## Cómo editar el contenido

Todo está en el bloque **CONFIGURACIÓN** al inicio del `<script>`:
`TRAKSYS` (situaciones), `BASICA` (fotos básica / no básica), `CAZA` (casos y zona de la anomalía en % de la foto) y `construirGuion()` (orden de láminas y dinámicas).
