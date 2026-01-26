Qué es?

Cómo el sistema valida datos y maneja errores, sin código.

🔹 ¿Es global o por módulo?

✅ Por módulo / vista

🔹 ¿Incluye inputs?

✅ Sí, aquí sí van las restricciones

Estructura recomendada
Vista	Campo	Tipo	Regla técnica	Capa
Horarios	Hora inicio	time	Obligatorio, HH:mm	Frontend / Backend
Horarios	Hora fin	time	Debe ser > hora inicio	Backend
Trimestres	Fecha inicio	date	≥ fecha actual	Backend

📌 Aquí NO se habla de UX, solo validación.