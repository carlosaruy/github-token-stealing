# VSCode github.dev Token Stealing - PoC Educativo

## Hacking Ético y Gestión de Incidentes - Universidad ORT Uruguay

> **⚠️ ADVERTENCIA**: Este es material **exclusivamente educativo**. Los archivos de este repositorio son ejemplos no funcionales diseñados para demostrar visualmente cómo opera una clase de vulnerabilidad. No ejecutan código malicioso real.

---

## ¿De qué trata este vulnerability?

Un atacante puede robar el token OAuth de GitHub de una víctima — con acceso a **todos sus repositorios privados** — con un solo click. El ataque fue documentado por Ammar Askar en 2024 y afectó a `github.dev`, la versión web de VSCode.

El token robado tiene permisos sobre todos los repos del usuario (públicos y privados), no solo el que estaba viendo.

### El ataque en una frase

> Un Jupyter notebook malicioso abierto en `github.dev` puede simular pulsaciones de teclado que instalan una extensión VSCode sin que el usuario lo note, y esa extensión extrae y exfiltra el token OAuth de GitHub.

---

## Demo interactiva en github.dev

**Para abrir la versión interactiva del notebook en tu navegador:**

```
https://github.dev/carlosaruy/github-token-stealing/blob/main/README.ipynb
```

Al abrir ese link en github.dev, podrás ejecutar cada celda del notebook y ver la simulación visual de cada fase del ataque.

---

## Estructura del repositorio

```
github-token-stealing/
├── README.md                          ← Este archivo
├── README.ipynb                       ← Demo interactiva (abrir en github.dev)
├── .vscode/
│   ├── extensions.json                ← Ejemplo: recomendación de extensión maliciosa
│   └── extensions/
│       └── example-extension/
│           └── package.json           ← Ejemplo: extensión local con keybinding
└── .gitignore
```

---

## Resumen técnico del vulnerability

Basado en el [blog post original de Ammar Askar](https://blog.ammaraskar.com/github-token-stealing/):

### 1. Vector de entrada: Webview sin validación de origen
`github.dev` carga notebooks Jupyter en un webview. El JavaScript dentro de ese webview puede llamar `window.dispatchEvent()` para emitir eventos de teclado sintéticos, y VSCode los procesa como si fueran pulsaciones reales del usuario.

### 2. Extensiones locales de workspace
VSCode permite que un repositorio incluya extensiones locales en `.vscode/extensions/`. Estas extensiones se cargan con **confianza de workspace** y pueden registrar keybindings. Al hacer `Ctrl+Shift+A` (aceptar notificación de extensión recomendada), la extensión local queda activa.

### 3. Instalación de extensión maliciosa con `skipPublisherTrust`
La extensión local registra un keybinding (ej. `Ctrl+F1`) que ejecuta `workbench.extensions.installExtension` con el flag `skipPublisherTrust: true`. Esto instala una extensión del marketplace saltando las validaciones de confianza de publisher.

### 4. Acceso al token y exfiltración
La extensión recién instalada accede a `context.secrets` de VSCode, donde `github.dev` almacena el token OAuth, y lo exfiltra a un servidor controlado por el atacante.

---

## Caso de estudio: Incident Response

Este vulnerability es un excelente caso de estudio para Incident Response porque:

- **Es un ataque de cadena**: varios controles débiles encadenados, ninguno obviamente crítico por sí solo
- **Zero interaction real**: el usuario solo abre una URL; no ejecuta nada manualmente
- **Token de larga vida**: los tokens OAuth de GitHub no tienen expiración automática corta
- **Scope excesivo**: el token de `github.dev` tiene permisos sobre todos los repos, no solo el actual
- **Difícil de detectar**: la instalación de extensiones ocurre silenciosamente
- **Logs dispersos**: la actividad maliciosa aparece en logs de GitHub, VSCode y red por separado

### Preguntas clave para la clase

1. ¿En qué capa del modelo de defensa en profundidad falló cada control?
2. ¿Cómo diseñarías un playbook de respuesta si un desarrollador de tu organización fue víctima?
3. ¿Qué métricas de detección configurarías en SIEM para identificar este patrón?

---

## Timeline del fix

| Fecha | Evento |
|-------|--------|
| Reporte a GitHub Security | Diciembre 2024 |
| Fix desplegado por GitHub | Enero 2025 |
| Divulgación pública | Febrero 2025 |
| VSCode Issue publicado | [#319593](https://github.com/microsoft/vscode/issues/319593) |

---

## Referencias

- **Blog post original**: https://blog.ammaraskar.com/github-token-stealing/
- **VSCode Issue**: https://github.com/microsoft/vscode/issues/319593
- **GitHub Token Security Docs**: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure
- **VSCode Workspace Trust**: https://code.visualstudio.com/docs/editor/workspace-trust

---

## Créditos

Vulnerability descubierto y documentado por **Ammar Askar** ([@ammar_askar](https://twitter.com/ammar_askar)).

Material educativo preparado para **Hacking Ético y Gestión de Incidentes** — Universidad ORT Uruguay, 2025.
