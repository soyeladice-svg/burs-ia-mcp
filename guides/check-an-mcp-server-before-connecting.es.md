# Cómo saber si un servidor MCP funciona antes de conectar tu agente

*30 de diciembre de 2026 · [English version](check-an-mcp-server-before-connecting.md)*

Que un servidor MCP aparezca en un directorio no quiere decir que funcione hoy. Estos son los últimos resultados de 65.931 servidores públicos al 30 de diciembre de 2026, 15:22 UTC. Casi todos se revisaron en las 24 horas anteriores.

| Resultado | Servidores | Parte |
|---|---|---|
| Funcionan sin pedir cuenta | 35.985 | 54,6 % |
| Piden iniciar sesión | 20.654 | 31,3 % |
| No responden como servidor MCP | 5.686 | 8,6 % |
| Funcionan solo en parte | 2.896 | 4,4 % |
| Piden una credencial y no explican cómo conseguirla | 710 | 1,1 % |

Antes de conectar tu agente, haz estas cinco revisiones.

## 1. ¿Responde como MCP?

Una página que abre no basta. El servidor debe completar el saludo y entregar su lista de herramientas. Puedes probarlo con MCP Inspector:

```bash
npx @modelcontextprotocol/inspector
```

## 2. ¿Pide cuenta?

No es una falla. Pero tu agente debe saberlo antes, no en mitad de una tarea.

## 3. ¿Funcionaba también la semana pasada?

De 20.046 sitios que funcionaban el 10 de diciembre, 616 fallaban el 29. Una sola prueba buena no alcanza.

## 4. ¿Cambió su lista de herramientas?

En 7 días, la huella de la lista cambió al menos una vez en 8.955 de 38.542 servidores (23 %). Muchos cambios son solo de texto, y algunos servidores entregan una lista distinta cada vez. Guarda una copia de lo que aprobaste y compárala.

## 5. ¿Qué dicen las descripciones?

Tu agente las lee como si fueran instrucciones. Léelas tú primero y usa un escáner de seguridad.

## Lo que ninguna revisión puede prometer

Que un servidor funcione no quiere decir que sea seguro. No le entregues claves en la primera prueba y empieza con acciones que solo lean.

## Cómo medimos

Cada revisión usa solo el saludo y la lista de herramientas. No ejecutamos las herramientas de nadie ni usamos credenciales. Una revisión al día no ve las caídas cortas.

Dos límites de estas cifras. Unos 370 de los 5.686 servidores contados como «no responden» nos pidieron ir más despacio (HTTP 429): están vivos. Y nuestra revisión diaria todavía empieza con el saludo antiguo `initialize`, que la versión 2026-07-28 de MCP eliminó, así que algunos servidores que solo hablan la versión nueva pueden aparecer como falla.

*Nota agregada el 30 de diciembre de 2026.*

Estas revisiones las hace Burs-IA, un proyecto independiente. Puedes probar un servidor gratis y sin cuenta en [burs-ia.com/check](https://burs-ia.com/check). Es una revisión técnica, no un certificado de seguridad.

Escrito con ayuda de IA. Las cifras son mediciones nuestras. Si algo está mal, abre un issue y lo corregimos.
