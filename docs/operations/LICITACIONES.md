# Departamento de Licitaciones (SECOP II)

Creado: 2026-12-11 (D-038). Diseño completo y datos de mercado: documento "Departamento de Licitaciones SECOP II · Domiwebb" (Claude Docs). Ningún dato de procesos o entidades se guarda en este repositorio: viven en Notion › 16 · LICITACIONES y en Drive › Domiwebb · Licitaciones.

## Quién hace qué

| Paso | Responsable | Cuándo |
|---|---|---|
| Buscar, filtrar, calificar y registrar | Rutina "DOMIWEBB · 14 Licitaciones (SECOP II)" | Lun a vie 7:27 (Bogotá) |
| Leer documentos y validar requisito por requisito | Rutina 14 | 7:27 y 13:27 (la de 13:27 solo procesa documentos nuevos en Drive) |
| Correo de aviso con el checklist | Rutina 14, a los destinatarios fijos aprobados | Al validar cada proceso |
| Poner las oportunidades en la agenda | 09 Director comercial | 8:17 |
| Confirmar en SECOP, decidir Ir / No ir, presentar | Dueño | Mismo día |
| Vigilar que la rutina corra y que no queden oportunidades sin decisión | 11 Auditor | 20:17 |
| Proponer mejoras (códigos, palabras, umbrales, habilidades) | 13 Investigador de mejoras | Días 10 y 25 |

## Proceso abierto
Un proceso está abierto solo si `fecha_de_recepcion_de` es posterior a la hora de la corrida, `estado_del_procedimiento` es Publicado o Abierto y `adjudicado` = No. La fase "Presentación de oferta" se queda así aunque el proceso ya esté en evaluación. Sin fecha de cierre: entra solo si se publicó en los últimos 3 días hábiles, y el dueño confirma el cierre.

## Filtros
- Prioridad A: 81112 (internet, web, soporte de software, nube), 81111 (desarrollo de software), 432315 (software de gestión).
- Prioridad B: 80101 (consultoría administrativa, MIPG), 84111 (contable y auditoría), 80111 (talento humano, solo procesos o sistematización).
- Prioridad C: 82101 y 80141 (publicidad y promoción), 80121 (jurídicos, solo con abogado habilitado aliado).
- Palabras clave, descartes y puntaje: ver `rutinas/14-licitaciones.txt` (PASOS 2 a 4).

## Validación de requisitos
Checklist con una fila por requisito: N°, requisito, dónde lo pide (documento y numeral), tipo, ¿cumplimos? (Sí / No / Parcial / Por confirmar), evidencia, acción y responsable, fecha límite. Revisa cronograma, jurídicos, financieros, técnicos, experiencia, económicos, garantías, forma de presentación, causales de rechazo y desempate. Un "No" no subsanable es BLOQUEANTE y cambia la sugerencia a No ir.

Documentos: primero la carpeta de Drive del proceso; luego la descarga pública de SECOP (`dmgg-8hin`, `url_descarga_documento`) con una petición normal. Sin captchas, sin iniciar sesión, sin cambiar la identidad del navegador. Si no se pueden descargar, el correo pide subirlos a Drive y la corrida de 13:27 los valida.

## Requisitos habilitantes de Domiwebb
- Fase 0: registro como proveedor en SECOP II, carpeta habilitante al día, ficha de experiencia con códigos UNSPSC, plantillas, tarifas públicas APROBADO en Notion 13, cotización de pólizas.
- Fase 2: RUP cuando haya 3 contratos públicos o un proceso de menor cuantía que lo justifique. Se renueva entre el 2 de enero y el quinto día hábil de abril.

## Indicadores (METRICS.md, sección Licitaciones)
Procesos revisados, presentados, ganados, tasa de adjudicación, valor adjudicado, tiempo alerta → decisión, valor perdido por no tener RUP, causas de pérdida.
