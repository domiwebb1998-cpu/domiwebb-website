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

## Evaluación económica (PASO 7B)
Presupuesto oficial frente a costos de Domiwebb (tarifas APROBADO de Notion 13) más el costo de cumplir requisitos: pólizas, estampillas y contribuciones del municipio o departamento, retenciones, ICA, IVA, GMF y costo de esperar el pago. Precio de mercado según procesos parecidos ya adjudicados. Referencia medida el 2026-12-10 en mínima cuantía UNSPSC 811 (4.390 procesos desde julio de 2025), descuento del ganador frente al precio base por número de ofertas: 0-1 oferta, 0 %; 2 ofertas, 3 %; 3-4, 11 %; 5 o más, 22 % (cuartil más agresivo, 38 %). Precio sugerido = el mayor entre el piso de margen y el precio esperado del ganador. Si queda 20 % o más por debajo del presupuesto, se prepara el desglose de costos por riesgo de oferta artificialmente baja (guía de Colombia Compra Eficiente). Veredicto: participar a un precio, participar con condiciones o no participar.

## Después del cierre: informe de evaluación y subsanación (PASO 11)
Se lee el informe de verificación o evaluación de cada proceso presentado. Se subsana lo que no da puntaje y ya existía antes del cierre, dentro del plazo: en mínima cuantía, el término que fije la invitación o, si no lo fija, hasta el fin del traslado del informe (Decreto 1082 de 2015, art. 2.2.1.2.1.5.2; Ley 1150 de 2007, art. 5, parágrafo 1, modificado por la Ley 1882 de 2018). No se puede subsanar la garantía de seriedad no entregada, hechos posteriores al cierre ni lo que cambie precio o puntaje. Se revisan también los demás proponentes por si procede una observación. Correo inmediato con lo que hay que subsanar y el plazo; las observaciones las radica el dueño.

## Aprendizaje (PASO 12)
Biblioteca de requisitos (qué se pide, con qué frecuencia y qué nos hizo subsanar o perder), calibración de precios (nuestro precio frente al ganador) y lecciones vigentes. El checklist marca "Ya nos pasó" en los requisitos que antes causaron problemas. El 13 Investigador y el Director leen estas secciones para proponer cambios.
