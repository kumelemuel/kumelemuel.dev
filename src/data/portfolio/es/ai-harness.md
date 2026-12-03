---
title: "AI Harness"
translationKey: "ai-harness"
summary: "Harness reutilizable para agentes de IA: mis principios de arquitectura y artesanía escritos una sola vez, empaquetados como plugins de Claude Code, verificados en CI y medidos con katas. Versión 1.0.0, probada adoptándolo en un backend real."
kind: lab
status: open-source
year: 2026
stack: ["Claude Code", "Python", "Rust", "Astro", "TypeScript", "GitHub Actions"]
links:
  repo: "https://github.com/kumelemuel/ai-harness"
order: 3
---

## Contexto

Cuando un agente de IA escribe código, las convenciones del equipo suelen vivir en la cabeza de alguien o repartidas en prompts que se contradicen. AI Harness reúne las mías (arquitectura hexagonal, manejo de errores, TDD, verificación y calidad de sitios web) en un solo lugar, sin atarlas a ninguna herramienta, y se las entrega al agente solo cuando las necesita. El 2 de diciembre de 2026 publiqué la versión 1.0.0, después de probarlo en un código real: la adopción completa en el backend de Kumenity.

## Qué construí

- **Principios como fuente de verdad** en `core/`, un archivo por tema, con identificadores estables (`HEX-4`, `ERR-2`, `WEB-7`). Cada principio tiene su regla, su fundamento, las violaciones típicas y cómo se verifica.
- **Dos plugins de Claude Code** publicados como _marketplace_: `craft-backend` (hexagonal, errores, TDD y Rust) y `craft-web` (principios web, Astro y proceso comercial). Incluyen _skills_, subagentes revisores y _hooks_.
- **Plantillas ejecutables** para Rust (un _workspace_ Cargo por capas, con tests de arquitectura) y para Astro en Cloudflare Workers, con e2e en Playwright y presupuestos de Lighthouse en el CI.
- **_Hooks_ que hacen cumplir las reglas**: tras cada edición formatean el archivo y corren los tests de arquitectura, y devuelven cada violación al agente con su ID. Antes de que el agente termine, exigen `clippy` y la suite completa en verde.
- **Una _skill_ de adopción** para llevar el harness a un backend que ya existe: auditoría, documento de estado, línea base, rebanadas y sincronización con cada versión nueva.
- **Un verificador de consistencia** en Python que falla si un ID citado no existe, si un enlace o symlink está roto, si un test citado como garantía no existe o si un plugin cambió sin subir su versión.
- **Katas de evaluación** que corren sesiones reales del agente sobre tareas típicas y miden si las resuelve bien y cuánto cuestan. Los tests de aceptación están ocultos y se copian cuando el agente termina, para no depender de los tests que escribió él.

## Decisiones

- **Una sola copia de cada principio**: las _skills_ enlazan los documentos de `core/` con symlinks en vez de copiarlos, así que no se desincronizan.
- **Una línea base que solo se achica**: al adoptar el harness en un código existente, las violaciones conocidas quedan en una línea base y un _hook_ bloquea cualquier edición que la haga crecer. En Kumenity bajó de 55 entradas a cero.
- **El código real corrige al harness**: la adopción en Kumenity dejó 13 propuestas de mejora para la plantilla Rust, los tests de arquitectura y las katas. La versión 1.0.0 las cerró todas, y cada sincronización documenta qué cambia en la línea base.
- **Medir antes de recomendar**: las katas mostraron que implementar con Sonnet y revisar con Opus cuesta un 24 % menos que usar solo Opus, con hallazgos comparables. Como revisor, Opus detectó las violaciones plantadas en 3 de 3 corridas, frente a 1 de 3 de Sonnet. Por eso el revisor de arquitectura fija su modelo. Una kata «ciega» planta cinco violaciones que pasan `clippy` y todos los tests, y el revisor las encuentra en las 3 corridas.
- **Toda regla dice cómo se verifica**: un inventario asigna a cada principio un mecanismo (test, herramienta o revisor), y el CI comprueba que esa promesa se cumpla.
- **Instalación por proyecto**: cada plugin se activa solo en el tipo de repositorio donde aplica, para que el agente no cargue reglas de backend en un sitio web.
