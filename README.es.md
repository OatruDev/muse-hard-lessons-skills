# muse-hard-lessons-skills

Skills de Muse probadas en batalla, nacidas de fallos reales de un agente: auditoría de herramientas virales, barandillas para créditos de generación, elegibilidad de cupones, barridos de correo honestos. Archivos `SKILL.md` para copiar y pegar — sin código, sin instaladores.

La mayoría de las skills se escriben desde la teoría. Estas se escribieron desde **correcciones**: cada una existe porque un asistente cometió ese error exacto con un usuario real, fue cazado, y la corrección quedó escrita como regla. Son pequeñas, se leen enteras, y se afilan con el tiempo: este repositorio es un documento vivo que se actualiza con lo que se va aprendiendo en el trabajo real.

**Sin autoinstalación.** Este repo rechaza a propósito el patrón de "pega este enlace y deja que tu agente lo instale". Lee la skill, copia tú mismo su carpeta a tu directorio de skills. Esa negativa es, en sí misma, una de las skills.

## Las skills

| Skill | El fallo que evita |
|---|---|
| [third-party-tool-claim-audit](skills/third-party-tool-claim-audit/SKILL.md) | Tu agente instaló una herramienta viral porque un post se lo ordenó: cookies copiadas y afirmaciones jamás verificadas en el código. |
| [paid-generation-credit-guardrails](skills/paid-generation-credit-guardrails/SKILL.md) | Tu agente quemó créditos de vídeo de pago con la orientación equivocada, y lo reintentó en silencio quemándolos otra vez. |
| [shopping-coupon-eligibility](skills/shopping-coupon-eligibility/SKILL.md) | Tu agente anunció un "precio récord" construido sobre un cupón que nunca aplicaba a ese producto. |
| [email-sweep-complete-coverage](skills/email-sweep-complete-coverage/SKILL.md) | Tu agente dijo "sin novedades" porque solo leyó el correo no leído; la novedad estaba en un mensaje ya abierto. |
| [external-model-crosscheck](skills/external-model-crosscheck/SKILL.md) | Tu agente preguntó a otra IA con la respuesta sugerida, recibió su propia opinión de vuelta y lo llamó segunda opinión. |
| [trip-planning-defined-scope](skills/trip-planning-defined-scope/SKILL.md) | Tu agente llamó "cerrado" a un itinerario definido solo hasta cierta fecha, y dio un total sin decir para cuántas personas era. |
| [skill-evaluation-security-reliability](skills/skill-evaluation-security-reliability/SKILL.md) | Tu agente adoptó la skill de un desconocido porque tenía 100k estrellas, sin notar que copiaba cookies, se autoactualizaba o no detectaba ataques escritos en tu idioma. |
| [spaced-learning-tutor](skills/spaced-learning-tutor/SKILL.md) | Tu tutor de IA te examinó de una palabra con una sílaba que nunca habías estudiado, y todas las preguntas siguientes perdieron tu confianza. |
| [mtg-judge](skills/mtg-judge/SKILL.md) | Tu agente de reglas falló de memoria, arrastró la carta de tu pregunta anterior al fallo siguiente y te obligó a buscar primero el nombre en inglés de tu propia carta en español. |
| [idea-discriminator](skills/idea-discriminator/SKILL.md) | Tu evaluador de ideas sentenció un negocio con cifras inventadas, llamó «ilegal» a una actividad regulada, no nombró ni un competidor — y su X/10 salió de una corazonada, no de una rúbrica. |
| [protocolo-compacto](skills/protocolo-compacto/SKILL.md) | Tus dos asistentes se delegan en frases completas: la coordinación se come el ahorro, las reglas permanentes se repiten en cada encargo y una letra mal puesta convierte «para» en «envía». |

## Instalación

1. Abre la skill que quieras y lee su `SKILL.md` completo. Son cortas a propósito.
2. Copia la carpeta de la skill a tu directorio de skills personalizadas de Muse (`~/workspace/custom-skills/`).
3. Nada más. No se ejecuta ningún script, no se descarga nada, y nadie escribe reglas en tus archivos globales excepto tú.

## Repositorio vivo

Estas skills se mantienen igual que se crearon: una lección aprendida en el trabajo real, verificada, se convierte en una edición aquí. Habrá correcciones, reglas afiladas y skills nuevas con el tiempo, cada una rastreable al fallo que evita. Ver [CHANGELOG.md](CHANGELOG.md).

## Licencia

MIT © OatruDev.
