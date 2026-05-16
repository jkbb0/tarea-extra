Dodge the Creeps + IA
Prototipo del juego Dodge the Creeps de Godot Engine, modificado para integrar un modelo de lenguaje (IA) que genera comentarios dinámicos durante el juego.
¿Qué hace la IA?

Al iniciar el juego genera un mensaje épico de bienvenida
Al perder genera un comentario sarcástico con tu puntaje

Tecnologías usadas

Godot Engine 4
Hugging Face Inference API — modelo katanemo/Arch-Router-1.5B

Requisitos

Godot 4.x
Conexión a internet
Token gratuito de Hugging Face

Configuración

Clona el repositorio y ábrelo en Godot
En main.gd reemplaza la línea:

gdscriptvar api_token = "hf_TU_TOKEN_AQUI"
con tu token personal de Hugging Face.
Nota
El modelo responde en inglés. Los mensajes aparecen en el HUD durante 5 segundos.
