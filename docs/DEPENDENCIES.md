
# Dependencias y seguridad

## Auditoría inicial — 29/12/2026

Durante la preparación del entorno de desarrollo
se realizó una auditoría de las dependencias del backend.

### Resultados

| Etapa | Vulnerabilidades |
|---|---:|
| Instalación inicial | 21 |
| Después de npm audit fix | 18 |
| Después de instalar Jest 30.4.2 | 10 |

### Vulnerabilidades pendientes

Las vulnerabilidades restantes son de gravedad moderada
y están relacionadas con dependencias transitivas de Jest:

- glob
- minimatch

### Decisión técnica

Se mantiene temporalmente Jest 30.4.2.

No se utilizará npm audit fix --force sin evaluar
previamente el impacto sobre las dependencias.

### Verificaciones

- La configuración inicial de Jest funciona correctamente.
- Las dependencias de producción no presentaron
  vulnerabilidades después de npm audit fix.
- Queda pendiente repetir la auditoría de producción
  después del cambio de versión de Jest.

### Seguimiento

Se revisarán periódicamente las dependencias y se
aplicarán las actualizaciones de seguridad compatibles.
### Verificaciones finales

- Jest 30.4.2 instalado y configurado correctamente.
- Smoke test ejecutado exitosamente.
- 0 vulnerabilidades detectadas en producción.
- 10 vulnerabilidades moderadas en dependencias
  de desarrollo, pendientes de seguimiento.
- No se utilizó npm audit fix --force.