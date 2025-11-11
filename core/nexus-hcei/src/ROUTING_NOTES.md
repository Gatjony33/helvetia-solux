# Nexus HCEI – Notas de Routing

Aquí se definirán las reglas de enrutado:

- Qué tipo de evento viene de cada sistema:
  - DAPI / H.TAG → eventos físicos (SOS, caídas, batería crítica, ubicación).
  - MAP → eventos sociales/laborales (match, conexión, alerta de comunidad).
  - VITA → eventos emocionales (pedir ayuda, crisis, check-ins de bienestar).

- Cómo se decide:
  - Qué se consulta a Guardian-AI.
  - Qué se registra en Blackbox-AI.
  - Qué se reenvía a:
    - Helvetia MAP (visualización)
    - Helvetia VITA (intervención emocional)
    - Contactos externos o servicios de emergencia.
