<html>
<body>
<!--StartFragment--><h3 data-start="315" data-end="330">¿Qué es?</h3>
<p data-start="331" data-end="385">Reglas <strong data-start="338" data-end="361">lógicas del negocio</strong>, no técnicas, no de UI.</p>
<h3 data-start="387" data-end="418">🔹 ¿Es global o por módulo?</h3>
<p data-start="419" data-end="430">✅ <strong data-start="421" data-end="430">Mixto</strong></p>
<ul data-start="431" data-end="530">
<li data-start="431" data-end="480">
<p data-start="433" data-end="480">Reglas <strong data-start="440" data-end="452">globales</strong> (aplican a todo el sistema)</p>
</li>
<li data-start="481" data-end="530">
<p data-start="483" data-end="530">Reglas <strong data-start="490" data-end="504">por módulo</strong> cuando solo afectan a uno</p>
</li>
</ul>
<h3 data-start="532" data-end="555">🔹 ¿Incluye inputs?</h3>
<p data-start="556" data-end="609">❌ No inputs<br data-start="567" data-end="570">
❌ No mensajes de error<br data-start="592" data-end="595">
❌ No botones</p>
<p data-start="611" data-end="644">Solo <strong data-start="616" data-end="643">condiciones del dominio</strong>.</p>
<h3 data-start="646" data-end="675">📋 Estructura recomendada</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
ID | Módulo | Regla de negocio | Descripción
-- | -- | -- | --


</div></div>
<h3 data-start="744" data-end="758">📌 Ejemplo</h3>
<p data-start="759" data-end="1071">| RN-01 | Horarios | No solapamiento | No pueden existir dos bloques de clase que se crucen en fecha y hora. |<br>
| RN-02 | Trimestres | Fechas válidas | La fecha de inicio debe ser menor a la fecha de fin. |<br>
| RN-03 | Global | Rol válido | Solo usuarios con rol autorizado pueden modificar información académica. |</p><!--EndFragment-->
</body>
</html>