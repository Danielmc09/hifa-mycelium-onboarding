# Hifa — Onboarding de Mycelium para Ventas

Prototipo no-code (hecho con [Lovable](https://lovable.dev)) del reto **"Comienza con tu segundo cerebro"** (Mycelium) — hackathon 30X, equipo **Quolix**.

Es un onboarding de Mycelium para el área de **Ventas**, pensado para una persona que nunca ha usado IA.

> **Alcance:** es un prototipo. Los clientes, cifras y fechas que aparecen son ejemplos, y el paso de registro es una propuesta nuestra.

## ¿Qué problema resuelve?

Que alguien de ventas entienda, desde el primer día, qué es Mycelium y para qué le sirve, sin saber nada de IA. El onboarding responde a los tres criterios del reto:

1. **Se entiende quién es la persona y qué necesita.**
2. **Se ve dónde vive la información del área** (pedidos, conversaciones con clientes, cotizaciones, visitas).
3. **Se comprende el valor desde el primer día.**

## Flujo del onboarding (4 pasos)

1. **Qué necesito resolver** — la persona dice qué quiere lograr.
2. **Crear cuenta** — registro (propuesta nuestra).
3. **Mis fuentes** — marca en qué fuente vive cada cosa de su área: pedidos, conversaciones con clientes, cotizaciones y visitas.
4. **Primera respuesta** — Mycelium responde usando **solo** las fuentes marcadas. Si no marcó ninguna, **no inventa nada y lo dice**.

```mermaid
flowchart LR
    A[1. Qué necesito resolver] --> B[2. Crear cuenta]
    B --> C[3. Marcar fuentes del área]
    C --> D{¿Marcó fuentes?}
    D -- Sí --> E[4. Respuesta con su fuente]
    D -- No --> F[4. Lo dice: no hay fuentes, no inventa]
```

## Los 3 casos de uso de Ventas

Cada caso muestra la pregunta real, la respuesta con su fuente, lo que hace Mycelium y **dónde la persona aprueba antes de que algo salga**.

| # | Pregunta | Qué resuelve |
|---|----------|--------------|
| 1 | ¿Qué clientes deberían haber pedido y no lo han hecho? | Detecta clientes que dejaron de pedir |
| 2 | ¿En qué va una cuenta antes de una visita? | Resume el estado de la cuenta antes de visitarla |
| 3 | ¿Cuál es la última cotización enviada y quién la aprobó? | Recupera la última cotización y su aprobación |

## Arquitectura

Principios de diseño del prototipo:

- **Respuestas ancladas a fuentes:** la respuesta usa únicamente las fuentes que la persona marcó en el paso 3.
- **Sin fuentes, sin invención:** si no hay fuentes marcadas, el sistema lo declara en vez de responder.
- **Aprobación humana:** en cada caso de uso, la persona aprueba antes de que algo salga.

```mermaid
flowchart TD
    P[Persona de Ventas] --> O[Onboarding de 4 pasos]
    O --> S[Fuentes marcadas: pedidos, conversaciones, cotizaciones, visitas]
    S --> R[Respuesta de Mycelium con fuente]
    R --> AP[Aprobación de la persona]
    AP --> OUT[Acción / salida]
```

**Herramienta no-code utilizada:** [Lovable](https://lovable.dev)

## Equipo

Quolix — Angel Daniel Mendieta Castillo, Esteban Barrios, Gabriel Chiari.
