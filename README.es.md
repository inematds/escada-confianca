# 🪜 Escalera de la confianza

🎬 Vídeo: https://www.youtube.com/watch?v=V-7fJ1SjlpQ

🎬 2.º video: https://www.youtube.com/watch?v=8GDrMRq15rc

[![Escalera de la confianza — tu agente solo dice listo después de probarlo](guia/assets/banner-es.jpg)](https://inematds.github.io/escada-confianca/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

Le pides algo a la IA, te dice listo y pierdes la tarde revisando. Una ingeniera de SpaceX despertó con 20 entregas listas de sus agentes. Con la **escalera de la confianza**, tu agente solo dice listo después de probarlo.

## Qué es

Cuando la IA dice “listo” sin haber probado, quien revisa eres tú, y eso se come la tarde. La **escalera de la confianza** es un método de tres peldaños para que tu agente de programación (Claude Code o Codex) solo entregue con prueba: usa lo que hizo como un usuario y muestra un recibo, pasa una evaluación con nota 10 de 10 y convierte cada error repetido en una regla que la computadora exige sola. Es para quien ya usa agentes de IA en el código y quiere revisar menos. El kit trae textos listos para pegar en tu proyecto y un ejemplo que corre solo con Python.

## 📖 Guía de uso

Guía completa (landing + paso a paso): **https://inematds.github.io/escada-confianca/guia/es/**

## El kit

- `kit/degrau1-prova/` — skill "probar antes de decir listo" + mapa de pantallas
- `kit/degrau2-nota/` — evaluación con nota y prompt del juez (otro modelo)
- `kit/degrau3-regra/` — el error se vuelve regla + registro de errores
- `kit/AGENTS-escada.md` — bloque para pegar en el CLAUDE.md / AGENTS.md
- `exemplo/escada.py` — los 3 peldaños en un ejemplo que corre solo con Python

```bash
python3 exemplo/escada.py cadastro_quebrado    # 0/3 peldaños
python3 exemplo/escada.py cadastro_corrigido   # 3/3: listo con prueba
python3 -m unittest discover -s tests -v
```

Requiere Python 3.9 o más nuevo, sin bibliotecas extra.

## Cuánto cuesta

La guía y el kit son gratuitos, y el ejemplo en Python corre sin gastar IA. Para usar el método en tu proyecto, necesitas tener acceso a Claude Code o a Codex. El kit no cobra por uso, pero cada prueba y corrección gasta el límite de tu plan. Revisa el precio en el sitio oficial.

- **🧠 IA:** El agente prueba lo que hizo, muestra el recibo, corrige hasta la nota 10 y propone reglas. Un segundo modelo puede ser el juez. Todo eso gasta el límite del plan.
- **⚙️ Programa, sin IA:** El ejemplo del registro corre en la computadora solo con Python: hace la prueba, pone la nota y exige la regla. Las pruebas y las reglas de tu proyecto también corren sin IA.

## Qué incluye el kit

Este kit te ayuda a que tu agente de programación solo diga “listo” después de mostrar prueba, y a que gastes menos tiempo revisando lo que hizo. Para eso, recibes lo siguiente:

**Las piezas de la escalera**

- **[Bloque de instrucciones para el agente (en portugués)](kit/AGENTS-escada.md)**: le dice al agente que pruebe, pase la nota y respete las reglas antes de escribir “listo”.
- **[Habilidad “probar antes de decir listo” (en portugués)](kit/degrau1-prova/SKILL.md)**: guía al agente para repetir el error, corregirlo, revisar de nuevo y entregar un recibo de lo que vio.
- **[Mapa de pantallas (en portugués)](kit/degrau1-prova/mapa-de-telas.md)**: muestra dónde está cada función de la app, cómo llegar y cómo saber que salió bien. Es una plantilla para completar.
- **[Guía de la evaluación con nota (en portugués)](kit/degrau2-nota/avaliacao.md)**: enseña a armar de 8 a 15 casos de prueba y trae el pedido para que el agente corrija hasta sacar 10.
- **[Prompt del juez (en portugués)](kit/degrau2-nota/juiz.md)**: le pide a otro modelo de IA una nota de 0 a 10, con diez criterios y el motivo de cada punto perdido.
- **[Guía “el error se vuelve regla” (en portugués)](kit/degrau3-regra/erros-viram-regra.md)**: explica cómo cambiar un error repetido por una regla automática y trae el pedido listo para el agente.
- **[Registro de errores](kit/degrau3-regra/registro-de-erros.csv)**: guarda cada error, dónde apareció, cuántas veces y la regla creada. Es una hoja de cálculo con una fila de ejemplo.

**Lo que viene incluido**

- **[Ejemplo de los tres peldaños](exemplo/escada.py)**: prueba un registro de usuarios en Python y muestra el recibo, la nota de 0 a 10 y si la regla se cumplió.
- **[Dos registros para comparar](exemplo)**: muestran el antes y el después: uno acepta un correo inválido y repetido, el otro rechaza los dos.
- **[Pruebas automáticas](tests/test_escada.py)**: revisan si el registro con error reprueba, si el corregido pasa con nota 10 y si los archivos del kit existen.

## Créditos

El método es de **Lauren Tan** (@poteto), ingeniera de software en SpaceXAI (equipo de Grok Bot), antes en Cursor.

- **Entrevista original** — workshop en vivo en Maven, "How Cursor Turned AI Agents Into Better Engineers" (12/08/2026): https://maven.com/p/e23d9c/how-cursor-turned-ai-agents-into-better-engineers
- **Copia del workshop en YouTube** (no oficial, publicada por terceros): https://www.youtube.com/watch?v=Cmoh-yR-usA
- **pstack**, su paquete de habilidades: https://github.com/cursor/plugins/tree/main/pstack
- Charla "All Code Is Slop (Except Mine)" (AI Engineer): https://www.youtube.com/watch?v=O_zcc6Xl12g
- Perfil: https://x.com/poteto

Detalles en [CREDITOS.md](CREDITOS.md) (en portugués). Licencia MIT. Hecho por [INEMA.CLUB](https://inema.club).
