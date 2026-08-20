# Backlog de arquitectura sprint 1

ID | Atributo | Foco | Historia de arquitectura | Prioridad
-- | -- | -- | -- | -- 
HA-06 | Disponibilidad funcional | Deteccion de fallas | Como socio de distribución, cuando solicito una cotización, dado que uno de los cálculos de Rating presenta un resultado diferente al de los demás y el sistema opera normalmente, quiero que se detecte y se oculte el resultado incorrecto mediante votación, para recibir una cotización válida sin interrupciones. Esto debe suceder en menos de 250 ms en el percentil 95 y el 100 por ciento de las cotizaciones debe recibir un resultado válido. | Alta
HA-10| Disponibilidad funcional | Enmascaramiento | Como sistema de perfilamiento, cuando una de sus instancias es retirada de operación por haber sido marcada como defectuosa, dado que existen solicitudes de perfilamiento en curso asignadas a esa instancia, quiero que esas solicitudes sean redistribuidas entre las instancias disponibles, para que ningún cliente quede sin su perfil de riesgo calculado. Esto debe suceder en menos de 10 segundos. | Alta

