<!-- Hero visual del laboratorio clandestino -->
<p align="center">
  <img alt="Laboratorio clandestino de agentes de IA — Rafael Cedillo" src="./lab-hero.jpg" width="100%">
</p>

<!-- Banner tipográfico adaptable (oscuro / claro) -->
<p align="center">
  <img alt="Rafael Cedillo · Laboratorio de agentes (modo oscuro)" src="./banner-dark.svg#gh-dark-mode-only" width="100%">
  <img alt="Rafael Cedillo · Laboratorio de agentes (modo claro)" src="./banner-light.svg#gh-light-mode-only" width="100%">
</p>

<p align="center">
  <img alt="Pulso del laboratorio" src="./pulse-divider.svg" width="100%">
</p>

```text
    ____  ___    _________    ________       __    ___    ____
   / __ \/   |  / ____/   |  / ____/ /      / /   /   |  / __ )
  / /_/ / /| | / /_  / /| | / __/ / /      / /   / /| | / __  |
 / _, _/ ___ |/ __/ / ___ |/ /___/ /___   / /___/ ___ |/ /_/ /
/_/ |_/_/  |_/_/   /_/  |_/_____/_____/  /_____/_/  |_/_____/
```

```text
          .---.                  rafael@rocm-lab
         /  _  \                 ---------------------------------------------
        |  (o)  |                Rol:      AI Engineer / AI Builder @ Redlemon
        |  /|\  |                Extra:    Founder @ Nexus Forge Technologies
         \_____/                 Origen:   Operaciones -> Sistemas de IA
       __|     |__               GPU:      AMD 8 GB VRAM (ROCm) + 62 GB RAM
      /  |  *  |  \              Modo:     Dirijo agentes; ellos teclean, yo respondo
     |   |_____|   |             Stack:    Python · FastAPI · LLMs · Agentes · Voz
      \___/   \___/              Alergias: Demos sin pruebas y pegamento genérico
```

> [!IMPORTANT]
> **Aviso de seguridad del laboratorio:** aquí no vendemos humo ni automatizaciones atadas con alambre. El modelo decide solo donde hace falta criterio; lo demás es código con pruebas, validadores y erratas documentadas.

---

## 🧪 Qué hago (y por qué desconfío de las demos)

Construyo agentes de IA y automatizaciones que se miden en el piso de operación, no en una diapositiva. Vengo de operaciones (almacén, logística, telecom y calidad), así que cuando alguien me enseña una demo perfecta sin pruebas, automáticamente busco dónde se rompe.

En casa corro modelos locales en una **GPU AMD de 8 GB con ROCm y 62 GB de RAM**. No, no es un centro de datos. Sí, funciona. Y sí, prefiero escribir mis propias integraciones antes que apilar conectores frágiles que nadie entiende cuando fallan a las 3 de la mañana.

<p align="center">
  <img alt="Pulso del laboratorio" src="./pulse-divider.svg" width="100%">
</p>

## 🛰️ Experimentos que sí puedes abrir

| Señal | Experimento | Qué hace de verdad (sin adornos) |
| :---: | :--- | :--- |
| 🖥️ | [**hackathon-frontier**](https://github.com/rafaelcedilloav-eng/hackathon-frontier) | Agente que opera aplicaciones por pantalla (VNC), sin API ni documentación. El modelo entiende y lee la pantalla; la validación, la guarda, el juez y el resumen son código. Trae su propia errata documentada. |
| 🧾 | [**atlas-amd-hackathon**](https://github.com/rafaelcedilloav-eng/atlas-amd-hackathon) | Cuatro agentes haciendo auditoría forense de documentos financieros con un Qwen3-14B afinado en AMD MI300X (ROCm). El modelo razona; Python con reglas revisa lo que dijo. |
| 🔊 | [**la-bocina**](https://github.com/rafaelcedilloav-eng/la-bocina) | Cobro al entregar con CoDi, por voz. La pantalla no se pone verde ni el teléfono canta hasta que el servidor verifica el aviso firmado del banco. Una bocina miente; esta no. |
| 🧠 | [**metabolismo-cognitivo**](https://github.com/rafaelcedilloav-eng/metabolismo-cognitivo) | Borrador de arquitectura de memoria persistente para una flota de agentes. Como dice el propio repo: no nos falta memoria, nos falta leerla. |

---

## 🧬 La arquitectura: Ariadna · Hipocampo · QUASAR · CAWI

<p align="center">
  <img alt="Arquitectura de 4 piezas: Ariadna · Hipocampo · QUASAR · CAWI" src="./tetrad-ariadna-hipocampo-quasar-cawi.png" width="100%">
</p>

- **Ariadna** verifica y deja trazabilidad (respuesta → claim → evidencia).
- **Hipocampo** (`v0.4.0`) es mi memoria personal inmutable en Rust + C++20: vaults aislados donde cada nota `.md` es la única fuente de verdad, inmutabilidad en 3 capas, manifiesto con hash encadenado, `recordar` en cascada 0→4 con un juez local que solo elige (nunca inventa texto) y 91 pruebas en verde. QUASAR puede usarlo como memoria vía MCP stdio.
- **QUASAR** es el harness de inferencia local en Rust y el punto de entrada del bucle de aprendizaje **Ariadna → QUASAR → CAWI**.
- **CAWI** es mi diseño propio de integración asíncrona continua de pesos, hoy en **v0.1 · EXPERIMENTANDO**.

---

## 🔓 Expedientes desplegables del laboratorio

<details>
<summary><strong>⚡ Abrir arquitectura de la flota (diagrama ASCII)</strong></summary>

```text
+-------------------------------------------------------------------+
|                     [ RAFAEL :: CRITERIO ]                        |
|           define objetivo, límites y qué SÍ se verifica           |
+---------------------------------+---------------------------------+
                                  |
                                  v
        +---------------------------------------------------+
        |                FLOTA DE AGENTES                   |
        |   [ Agente 1 ]    [ Agente 2 ]    [ Agente N ]    |
        |     explora         construye       revisa        |
        +-------------------------+-------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|               [ CÓDIGO :: VALIDADOR / JUEZ / REGLAS ]             |
|    si no pasa pruebas o no hay evidencia, NO sale a producción    |
+---------------------------------+---------------------------------+
                                  |
                                  v
                   [ OPERACIÓN REAL + ERRATA ]
```

</details>

<details>
<summary><strong>📜 Leer las 5 leyes del laboratorio</strong></summary>

1. **Primero el piso, luego la demo.** Si no aguanta la operación real, no cuenta.
2. **El modelo propone, el código comprueba.** Un juez, un validador o una regla siempre tiene la última palabra.
3. **Cada entrega dice lo que NO se verificó.** Si no lo probé, lo digo aunque duela.
4. **Los errores se documentan.** Una errata bien contada vale más que un «todo salió perfecto».
5. **Integraciones propias antes que herramientas de pegamento.**

</details>

<details>
<summary><strong>🧬 Cuaderno clasificado: CAWI (diseño propio — v0.1 · EXPERIMENTANDO)</strong></summary>

```text
  [ tarea en curso ] ---> [ señal / error ] ---> ( cola asíncrona )
                                                        |
                                                        v
  [ modelo en operación ] <--- [ integración de pesos ] (CAWI)
```

- **CAWI · Continuous Asynchronous Weight Integration:** concepto y diseño propio documentado en `rafaelcedillo.dev` para que un modelo mejore mientras trabaja.
- **Estado real:** **v0.1 · EXPERIMENTANDO** — el primer experimento ya corrió, está preregistrado y sigue activo; cada resultado se queda en el repo.

</details>

<details>
<summary><strong>🏅 Certificaciones y credenciales verificables</strong></summary>

- **AMD ROCm Certified Associate** (2026)
- **AMD AI Academy:** AI on AMD · Introduction to AI on AMD AI PC · Introduction to AI Agents
- **Anthropic Academy:** Claude in Action · Claude Code 101 · AI Fluency for Builders

</details>

> [!TIP]
> Si entraste buscando gráficos de estrellitas, trofeos rotos o una serpiente comiéndose mis commits, aquí no hay: prefiero enseñar sistemas que aguantan pruebas.

---

## 📡 Señal abierta

[🌐 rafaelcedillo.dev](https://rafaelcedillo.dev) · [💼 LinkedIn](https://www.linkedin.com/in/rafael-cedillo-72a5ba1b9/)

```text
[EOF] // Hecho a mano, con agentes mirando por encima del hombro.
```
