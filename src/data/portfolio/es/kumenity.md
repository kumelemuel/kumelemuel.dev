---
title: "Kumenity"
translationKey: "kumenity"
summary: "Backend en Rust para una plataforma de comunidades, con arquitectura hexagonal verificada por tests. Fue el primer código real donde adopté mi harness de IA: 45 rebanadas medidas, de 55 violaciones a cero."
kind: lab
status: open-source
year: 2026
stack: ["Rust", "Axum", "Tokio", "JWT", "Argon2", "Claude Code"]
links:
  repo: "https://github.com/kumelemuel/kumenity-backend-rust"
order: 1
---

## Contexto

Kumenity es el backend de una plataforma para crear y gestionar comunidades. Nació en 2025 como laboratorio de **arquitectura hexagonal** y **diseño guiado por el dominio (DDD)** en Rust. Entre el 19 de noviembre y el 2 de diciembre de 2026 se convirtió en el primer caso real de **AI Harness**: adopté sus principios en un código que ya existía, con un agente de IA haciendo los cambios y yo decidiendo y revisando cada paso. Sigue en desarrollo y todavía no tiene usuarios.

## Qué construí

- **Un _workspace_ de Cargo con un crate por capa**: cada contexto delimitado se separa en `domain`, `application`, `infrastructure` y `api`. Un `kernel` reúne los tipos comunes, `edge/http` traduce a HTTP y `apps/server` arma todo (_composition root_). Así, el compilador impide que el dominio importe Axum.
- **`iam` (identidad y acceso)**: registro, verificación de la cuenta con un código de 6 dígitos, identificación y autenticación, en `/auth/register`, `/auth/verify`, `/auth/identify` y `/auth/authenticate`. Las contraseñas se guardan con Argon2 y las sesiones usan JWT.
- **`communities`**: creación de comunidades con nombre y _slug_ únicos, cuyo dueño es la cuenta autenticada (`/communities/create`).
- **Dos árboles de errores**: los fallos esperados del negocio (`Failure`) van separados de los excepcionales (`Fault`). El borde HTTP los traduce a Problem Details (RFC 9457), y un pánico se captura y responde con un 500 sin filtrar detalles.
- **Tests de arquitectura** en `tools/architecture`: 163 de los 491 tests leen el código y los `Cargo.toml`, y fallan si el núcleo importa un framework, un puerto tiene la forma equivocada o un error de aplicación implementa `std::error::Error`.

## Decisiones

- **Adoptar por rebanadas, con un trinquete**: la auditoría inicial encontró 140 hallazgos y una línea base de 55 violaciones conocidas que solo podía achicarse (un _hook_ bloquea al agente si intenta agregar una). En 45 rebanadas y 65 PRs quedó vacía, y sigue así: una violación nueva se corrige en el mismo PR que la introduce.
- **Un núcleo sin dependencias**: el dominio no conoce Axum, `serde` ni `uuid`. Los identificadores llegan por un puerto `IdGenerator`, y los objetos de valor validan al crearse, así que un email, un _slug_ o una contraseña no pueden existir en un estado inválido.
- **Borrar lo que no tenía comportamiento**: las membresías, las políticas de ingreso y los eventos eran andamiaje sin uso. Los retiré en lugar de mantenerlos, y vuelven cuando haya un caso de uso que los pida.
- **No revelar si una cuenta existe**: al autenticar una cuenta inexistente se verifica igual un hash señuelo, para que la respuesta tarde lo mismo que con una contraseña incorrecta. Lo que falta antes de tener usuarios (cerrar la enumeración en `identify` y `verify`, limitar los intentos del código y hacérselo llegar al usuario) está anotado como trabajo pendiente, con su tamaño.
- **Medir el proceso, no solo el resultado**: los tests pasaron de 212 a 491, con una cobertura de líneas del 96,6 %, y la adopción costó $205,63 en tokens. Una rebanada grande costó en promedio 2,7 veces una chica. Las fricciones se convirtieron en 13 propuestas para el harness, que la versión 1.0.0 cerró todas.
