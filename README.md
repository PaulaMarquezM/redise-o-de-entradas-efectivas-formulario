# ✚ Registro de pacientes · Clínica San José

> Rediseño de entradas efectivas: una experiencia de admisión clara, validada y adaptable a cada paciente.

![Vista del formulario](design/registro-preview.svg)

## Caso y objetivo

La Clínica San José necesita reducir los errores y demoras de su registro de pacientes. El formulario heredado pide todos los campos en una pantalla extensa, obliga a llenar información que no corresponde a cada persona y pierde el trabajo al ocurrir un error.

La propuesta es una interfaz web en **cuatro pasos**, diseñada para recepción y pacientes que se registren desde un dispositivo móvil. El formulario revela datos solo cuando son pertinentes, valida en el momento oportuno y conserva el progreso durante el flujo.

## 📁 Archivos del proyecto

```text
.
├── index.html                 # Formulario interactivo
├── styles.css                 # Diseño responsive y accesible
├── script.js                  # Validación, pasos y lógica condicional
└── design/registro-preview.svg # Evidencia visual
```

## Paso 1 · Deficiencias y selección de controles

| Deficiencia del formulario heredado | Control o lógica propuesta | Justificación |
|---|---|---|
| Las opciones cerradas se escriben manualmente: género, tipo de sangre y respuesta de seguro. | **Select** para género/tipo de sangre; **radio buttons** para el seguro. | Evita variantes y errores de escritura. Los radios muestran con claridad las dos alternativas mutuamente excluyentes. |
| Se exigen datos del representante y de póliza a todas las personas. | **Campos condicionales** por fecha de nacimiento y cobertura elegida. | Si la edad calculada es menor de 18 se solicita representante; si se selecciona “No tiene seguro”, la póliza desaparece y se registra atención particular. |
| Se escriben fecha, hora, edad y formatos sensibles a error. | **Date picker**, cálculo automático de edad y fecha/hora de ingreso generada por el sistema. | Elimina duplicación, previene fechas inválidas y libera tiempo de recepción. |
| Los errores solo se conocen al final y se pierde todo al reiniciar. | **Validación por campo y por paso**, mensajes junto al control y estado de borrador. | Corrige el problema cerca de su origen y protege el trabajo ya ingresado. |

## Paso 2 · Tabla de respuesta a eventos

| Evento del usuario | Acción del sistema | Feedback visual | Feedback textual |
|---|---|---|---|
| Ingresa una fecha de nacimiento de un menor de 18 años | Calcula la edad y activa los datos del representante en el paso de contacto. | Aparece una nota informativa y una sección verde suave. | “Se requieren datos del representante legal”. |
| Elige “Sí, tiene cobertura” | Muestra aseguradora y número de póliza; ambos pasan a ser obligatorios. | La tarjeta seleccionada se destaca y la sección se despliega. | No interrumpe; los campos indican lo requerido. |
| Elige “No tiene seguro” | Oculta póliza y marca el ingreso como particular. | Muestra confirmación con icono ✓ y deja de mostrar campos irrelevantes. | “Registraremos el ingreso como particular”. |
| Escribe un correo inválido o teléfono incompleto | Verifica formato al interactuar/avanzar de paso. | Borde rojo, fondo tenue y foco visible en el control. | “Ingresa un correo con formato válido” o “Ingresa al menos 9 dígitos”. |
| Pulsa Continuar con datos obligatorios vacíos | Mantiene el paso actual y valida los controles requeridos. | Los campos problemáticos se resaltan y muestran mensaje junto a ellos. | “Este campo es obligatorio”. |
| Crea el expediente con información válida | Valida el último paso y confirma el registro. | Modal de éxito con símbolo ✓. | “Expediente creado”. |

## Paso 3 · Justificación del diseño

### Modelo conceptual de la entrada

| Dimensión | Decisión aplicada |
|---|---|
| **Información — qué capturar** | Se eliminó la edad como dato manual —se deduce de la fecha de nacimiento— y se automatizó la fecha/hora de ingreso. Los datos de representante, aseguradora y póliza se solicitan únicamente cuando el caso los necesita. |
| **Presentación — cómo capturar** | La información se divide en Identidad, Contacto, Cobertura y Consulta. Cada paso tiene una pregunta clara, pocos controles a la vez, etiquetas persistentes y acciones “Anterior/Continuar”. |
| **Contexto — quién y dónde** | El diseño sirve a recepcionistas con alta carga y a pacientes móviles: es responsive, evita memorizar formatos, usa controles nativos y mantiene el estado durante la interacción. |

### Principios de diseño y color

- **KISS (simplicidad):** se muestran solo los datos que aplican a la persona y cada paso tiene una única tarea principal. Se evita pedir que el usuario escriba “NO TIENE” o guiones.
- **Consistencia y retroalimentación:** los mismos estilos de campo, mensajes cercanos, barra de pasos y botones se repiten en toda la experiencia. La persona siempre sabe dónde está y qué debe corregir.
- **Color y accesibilidad:** el verde identifica progreso y confirmación; el rojo comunica error. No dependen solo del color: se acompañan de texto, iconos y bordes. Los estados de foco ofrecen contraste alto para navegación por teclado y los controles mantienen etiquetas visibles.

## Paso 4 · Evidencia digital

- **Tecnología:** HTML5, CSS3 y JavaScript Vanilla.
- **Interacciones implementadas:** pasos navegables, validación contextual, cálculo de minoría de edad, campos de seguro condicionales, contador de caracteres, reinicio seguro y confirmación de registro.
- **Cómo visualizar:** descarga o clona el repositorio y abre [`index.html`](index.html) en un navegador moderno. No requiere instalación.

## Nota académica

Los datos introducidos son simulados y el diseño se entrega exclusivamente con fines educativos. Un sistema real requeriría autenticación, cifrado, auditoría y cumplimiento de la normativa aplicable a información clínica.
