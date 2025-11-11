# Nexus HCEI – Meta-orquestador Helvetia

Nexus HCEI es el **cerebro coordinador** del ecosistema Helvetia Solux.

## Rol principal

- Conectar y orquestar:
  - Dispositivos físicos (H.TAG / DAPI)
  - Plataformas (Helvetia MAP, Helvetia VITA, Helvetia Business, etc.)
- Aplicar el núcleo ético (Guardian-AI) antes de ejecutar acciones críticas.
- Mantener un rastro claro de:
  - Qué sistema pidió qué,
  - Qué decisión se tomó,
  - Cuándo y con qué impacto.

## Flujo conceptual

1. Un módulo (ej. DAPI, MAP o VITA) envía un **evento** o una **petición** a Nexus.
2. Nexus:
   - Valida con **Guardian-AI** (filtro ético),
   - Registra el evento en **Blackbox-AI**,
   - Decide qué hacer y a quién llamar (MAP, VITA, notificaciones, etc.).
3. Devuelve una respuesta al módulo que la pidió.

Nexus HCEI no es una app de cara al usuario final.
Es la **IA de coordinación interna** que mantiene coherente el ecosistema Helvetia.
