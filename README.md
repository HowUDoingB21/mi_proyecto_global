# Misión Meteorum — Vehículo T-03

**Reporte de Proyecto Integrador**
Universidad Marista de Guadalajara — Departamento de Ingeniería Aeroespacial
Equipo de ingeniería: **Orbital Dynamics** (Proyecto Trinity)

Integración de un sistema de control aerodinámico activo por aletas canard y un subsistema de separación de etapas por Hot-Staging para garantizar la estabilidad de vuelo en régimen transónico del vehículo T-03 de la misión Meteorum.

---

## Resumen ejecutivo

Este proyecto documenta el diseño, modelado computacional e integración del vehículo lanzador experimental de doble etapa **T-03**. El problema central es la **estabilidad aerodinámicamente marginal de la segunda etapa**, cuyo margen estático de solo **0.178 calibres** (muy por debajo del umbral mínimo de 1.0 calibre recomendado por la Tripoli Rocketry Association) obliga a un sistema de control activo por aletas canard, gobernado por la computadora de vuelo embebida **Caronte V1**.

Se documenta el diseño completo de los subsistemas mecánico, electrónico y de software; la lógica de separación de etapas mediante **Hot-Staging** con una PCB analógica basada en temporizadores NE555 en cascada; y un simulador dinámico de seis grados de libertad (**Trinity 6-DOF**) usado para validar la autoridad de control.

**Resultado principal:** las simulaciones confirman la viabilidad del vuelo, con un apogeo proyectado de **3,291 m AGL** para la segunda etapa, y tasas angulares controladas dentro de los límites operativos de los actuadores (inclinación máxima < 2.14° durante todo el ascenso transónico).

**Palabras clave:** control activo, canard, Filtro de Kalman Extendido, Hot-Staging, 6-DOF, cohetería experimental, EKF9, PID, YOLOv8n.

---

## Motivación técnica

La cohetería experimental universitaria exige que un equipo reducido de ingenieros domine simultáneamente aerodinámica, mecánica estructural, propulsión de combustible sólido, electrónica embebida de tiempo real y software de control de misión.

- En **régimen transónico** (Mach 0.8–1.2), el centro de presiones (CP) se desplaza abruptamente hacia la popa del cohete, alterando el balance de estabilidad.
- El sobredimensionamiento pasivo de aletas (solución convencional) incrementa el arrastre de onda y penaliza el apogeo.
- La segunda etapa (*sustainer*) del T-03 vuela de forma independiente con solo **0.178 calibres** de margen estático — muy cerca de la inestabilidad no guiada.
- Sin corrección activa, cualquier perturbación angular puede derivar en divergencia y pérdida total de trayectoria antes del apogeo.

**Solución propuesta:** control activo por aletas canard en lazo cerrado, operado por un algoritmo PID discreto a 100 Hz en Caronte V1, alimentado por un Filtro de Kalman Extendido de nueve estados (EKF9).

---

## Pregunta de investigación

**General:** ¿Es posible garantizar la estabilidad aerodinámica activa de un vehículo lanzador experimental de combustible sólido con margen estático pasivo de 0.178 calibres en la segunda etapa, mediante un sistema de actuación canard en lazo cerrado que opere en régimen transónico, validado exclusivamente mediante simulaciones 6-DOF?

**Específicas:**
1. ¿Cómo influyen la presión dinámica y el número de Mach en los límites de saturación mecánica y deflexión máxima de las aletas canard, y cómo se implementa este límite en el firmware de Caronte V1?
2. ¿Es posible garantizar la recuperación autónoma de una etapa descartada mediante lógica secuencial analógica (temporizadores NE555), sin vínculo eléctrico con la computadora de vuelo principal?
3. ¿Qué correlación existe entre el simulador Trinity 6-DOF y los coeficientes aerodinámicos obtenidos vía la API de SimScale?

---

## Especificaciones del vehículo

### Configuración de despegue (S1 + S2 ensambladas)

| Parámetro | Valor | Unidad |
|---|---|---|
| Longitud total | 280 | cm |
| Diámetro externo del fuselaje | 11.5 | cm |
| Diámetro interno del fuselaje | 11.1 | cm |
| Masa total al despegue | 13,457 | g |
| CG desde nariz | 193 | cm |
| CP desde nariz | 212 | cm |
| Margen de estabilidad | 1.71 | calibres |
| Material del fuselaje | Fibra de carbono bi-axial | — |

### Configuración de segunda etapa independiente (post-separación)

| Parámetro | Valor | Unidad |
|---|---|---|
| Longitud | 180 | cm |
| Diámetro externo | 11.5 | cm |
| Masa total (S2) | 5,587 | g |
| CG desde nariz (S2) | 121 | cm |
| CP desde nariz (S2) | 123 | cm |
| Margen de estabilidad | **0.178** | calibres |
| Material del fuselaje | Fibra de carbono bi-axial | — |

### Nariz ojival
Geometría ojival tangente, longitud 46 cm, diámetro de base 11.5 cm, **fibra de vidrio** (RF-transparente, necesaria para telemetría LoRa y GPS).

### Aletas traseras de primera etapa (pasivas)

| Parámetro | Valor |
|---|---|
| Cuerda de raíz | 25 cm |
| Cuerda de punta | 7 cm |
| Semienvergadura | 12.3 cm |
| Ángulo de flechado | 49.7° |
| Espesor | 6 mm |

### Aletas canard de control activo (segunda etapa)

| Parámetro | Valor |
|---|---|
| Perfil alar | NACA 0008 (simétrico) |
| Cuerda de raíz | 15 cm |
| Cuerda de punta | 6 cm |
| Semienvergadura | 7.4 cm |
| Ángulo de flechado | 39° |
| Espesor | 5 mm |
| Material | Fibra de carbono bi-axial |

---

## Perfil de vuelo (misión Meteorum)

Plataforma de lanzamiento a 1,350 m sobre el nivel del mar (MSL); altitudes reportadas en AGL.

| T+ (s) | Evento | Alt. AGL (m) | V (m/s) | Fase FSM |
|---|---|---|---|---|
| 0.00 | Ignición y despegue (S1) | 0 | 0 | PHASE_POWERED_1 |
| 4.00 | Burnout S1 (MECO) | 516 | 237.0 | PHASE_STAGING |
| 10.00 | Fin del coasting / Hot-Staging | 1,512 | 117.5 | PHASE_STAGING |
| 10.00 | Ignición S2 + activación PID | 1,512 | 117.5 | PHASE_POWERED_2 |
| 10.00 | Inicio temporizador NE555 (S1) | — | — | (S1 autónomo) |
| 12.56 | Burnout S2 (SECO) | 1,916 | 217.5 | PHASE_COASTING |
| ≈13 | Apogeo S1 | 1,907 | ≈0 | (S1 autónomo) |
| 20.00 | Despliegue paracaídas S1 (NE555) | — | — | (S1 autónomo) |
| 28.08 | **Apogeo S2 (objetivo: 3,291 m AGL)** | 3,291 | 0 | PHASE_APOGEE |
| 28.08+ | Despliegue paracaídas S2 (Pyro1) | 3,291 | 0 | PHASE_DESCENT |
| — | Aterrizaje S2 (vt = 10 m/s) | 0 | 10.0 | PHASE_LANDED |

El evento más crítico es el **Hot-Staging en T+10.00 s**: ignición del motor de segunda etapa (Pyro4), activación simultánea del lazo de control canard, y disparo del secuenciador NE555 de primera etapa — momento en que se interrumpe el vínculo eléctrico entre etapas.

---

## Arquitectura del sistema

### 1. Computadora de vuelo — Caronte V1 (Rev 9.0)

Microcontrolador **STM32F405RGT6** (ARM Cortex-M4 con FPU).

| Componente | Modelo | Bus | Función |
|---|---|---|---|
| IMU primaria | ICM-45686 | I2C (0x68) | Giróscopo + acelerómetro |
| Acelerómetro alta-G | ADXL375 | I2C (0x53) | ±200 g, respaldo en fases propulsivas |
| Barómetro | MS5611 | I2C (0x77) | Altitud barométrica |
| GPS | NEO-6M | UART1, 9600 bps | Posición |
| Telemetría | E32-900T20D | UART6, 9600 bps | LoRa 915 MHz |
| Servos (×4) | 25 kg·cm | PWM | Aletas canard |
| Pirotécnicos (×4) | MOSFET IRLB8721PBF | GPIO | Pyro1–4 |
| Confirmación de separación | Pines de continuidad | GPIO | Ret1/Ret2 |
| Cámara | RunCam Split 4 V2 | UART soft | Video de vuelo |
| Almacenamiento | microSD | SDIO | Registro de vuelo |

El sistema conmuta automáticamente del IMU primario (±20 g) al acelerómetro de respaldo ADXL375 (±200 g) cuando la aceleración supera 18 g, con histéresis de retorno a 15 g.

### 2. Estimación de orientación — EKF9

Filtro de Kalman Extendido de **nueve estados** para estimar orientación y altitud en tiempo real. Durante el modo de alta-G, el ruido de proceso de velocidad vertical se incrementa ×25 y el ruido de bias de aceleración ×5.

### 3. Control activo — PID discreto

Controlador PID discreto de tres canales a **100 Hz**, con inversión dinámica que implementa el teorema de Euler completo (tensor de inercia, incluyendo productos de inercia no nulos y compensación del término giroscópico ω × (Iω)).

### 4. Módulo de actuación canard

Base estructural en PETG, rodamientos concéntricos escalonados, cuatro servomotores de 25 kg·cm, varillas M3 con rótulas.

- Relación de transmisión: i = 25 mm / 20 mm = 1.25
- Eficiencia mecánica: η = 0.85
- Torque disponible en el eje de la aleta: τ = 2.656 N·m
- Fuerza de sustentación máxima tolerable: L_máx = 110.7 N

### 5. Separación de etapas — Hot-Staging analógico

Secuenciador de primera etapa basado en cascada de temporizadores **NE555**:
- Off-Delay (U2): T1 = 11.00 s
- On-Delay (U4): T2 = 9.24 s
- Temporización total certificada: **20.24 s**
- Conmutación pirotécnica: MOSFET IRLB8721PBF (Ron < 10 mΩ)
- Alimentación autónoma: batería de 9 V

Ventaja de diseño: no depende de ningún componente programable susceptible a reinicios inducidos por transitorios eléctricos del disparo pirotécnico.

### 6. Subsistema de recuperación

Actuador pirotécnico lineal con cilindro central de cobre (Ø interno 12.7 mm) como cámara de presión, dos varillas guía con rodamientos lineales, bulkheads de aluminio para alineación concéntrica. Diámetros de paracaídas calculados para velocidad terminal de 10 m/s. Carga de pólvora negra FFFG calculada por gramaje.

### 7. Sistema de visión artificial — SGPC

Pipeline **YOLOv8n + ByteTrack + Filtro de Kalman 2D** para seguimiento (locking) de aeronaves tipo caza, con tolerancia a oclusiones ópticas de hasta 15 cuadros consecutivos. Modelo ajustado por fine-tuning en 10 épocas sobre un dataset especializado.

---

## Herramientas de software desarrolladas

| Herramienta | Función |
|---|---|
| **Trinity 6-DOF** | Simulador dinámico de seis grados de libertad; integrador RK45 continuo con retención de orden cero (ZOH) para el controlador digital de 100 Hz; modelo de masa variable con teorema de Steiner |
| **SimSweep** | Barrido CFD paramétrico automático vía API de SimScale; genera coeficientes aerodinámicos CL(α, V) y CD(α, V) |
| **AeroSim Analyzer** | Posprocesamiento CFD; ajuste de superficies polinomiales bivariables (poly2d) y splines cúbicos C² sobre la nube de puntos CFD |
| **PlyPlanner** | Planificador de manufactura de materiales compuestos; algoritmo de anidamiento Skyline/MaxRects para optimizar el uso de rollo de fibra de carbono |

**Manufactura del liner interno:** proceso **VARTM** (Vacuum Assisted Resin Transfer Molding), fibra de carbono bi-axial impregnada con resina epóxica, curado bajo vacío (p_vac ≈ −0.09 MPa), adherida monolíticamente al tubo de aluminio de la cámara de combustión (sin agente desmoldeante, para garantizar la interfaz química grano-liner del motor APCP).

---

## Marco normativo

El diseño se documenta como conforme a:

- **Legislación mexicana:** Ley Federal de Armas de Fuego y Explosivos (LFAFE), Ley de Aviación Civil.
- **AFAC:** solicitud de autorización y NOTAM para operación de cohetería experimental.
- **IFT (México):** banda ISM de 915 MHz. EIRP del sistema de telemetría: 21.65 dBm / 146.22 mW — **3.65 % del límite máximo permitido** (36 dBm / 4 W).
- **SEDENA:** regulación de materiales energéticos.
- **Tripoli Rocketry Association (TRA):** criterio de bloqueo por ángulo crítico (θ < 20° antes de ignición de segunda etapa) implementado en `checkArm()`; en simulación, el ángulo máximo observado es <3° (margen de 17°). Detección de apogeo con confirmación dual barométrica + inercial (redundancia EKF9).
- Estándares internacionales de cohetería experimental (NFPA 1127, FAA Part 101).

---

## Resultados principales

### Coeficientes aerodinámicos (barrido SimSweep)

| Mach | AoA (°) | C_D | C_N | x_CP (cm) | SM (cal.) |
|---|---|---|---|---|---|
| 0.3 | 0.0 | 0.412 | 0.000 | 123.0 | 0.178 |
| 0.5 | 2.0 | 0.438 | 0.214 | 122.8 | 0.157 |
| 0.8 | 4.0 | 0.521 | 0.447 | 122.3 | 0.113 |
| 1.0 | 2.0 | 0.687 | 0.312 | 124.1 | 0.270 |
| 1.2 | 4.0 | 0.598 | 0.489 | 124.8 | 0.330 |
| 1.5 | 2.0 | 0.502 | 0.287 | 125.2 | 0.365 |

El margen estático disminuye en el ascenso transónico, con mínimo entre Mach 0.5–0.9 (migración del CP hacia proa), y se recupera en régimen supersónico.

### Motor de segunda etapa (APCP)
Duración de quemado t_b = 4.00 s. Impulso total obtenido integrando la curva de empuje; interpolación lineal en el integrador RK45 vía `scipy.interpolate.interp1d`.

### Curva de atenuación de deflexión canard

Tres regiones operacionales identificadas (rango 10–350 m/s):

| Condición de vuelo | V (m/s) | L₁₀ (N) | τ_roll (N·m) | δ_máx (°) |
|---|---|---|---|---|
| Umbral de atenuación | 68.4 | 7.1 | 0.62 | 35.0 |
| Hot-Staging (T+10.00 s) | 117.5 | 21.0 | 1.84 | ≈22 |
| Burnout S2 (T+12.56 s) | 217.5 | 68.2 | 5.96 | 14.4 |
| Mach 1.2 (velocidad pico) | 350.0 | 151.9 | 13.3 | 7.85 |

- **Zona 1 — Autoridad plena** (V ≤ 68.38 m/s): deflexión máxima nominal disponible.
- **Zona 2 — Atenuación dinámica** (68.38 < V ≤ 236.6 m/s): δ_máx decae según δ_máx ∝ V⁻².
- **Zona 3 — Margen crítico** (V > 236.6 m/s): deflexión severamente restringida (<7.85° cerca de Mach 1.2).

Pese a la reducción angular, el sistema exhibe **autoridad compensada**: la fuerza generada por un ángulo fijo crece cuadráticamente con la velocidad.

### Validación cruzada Trinity 6-DOF vs. OpenRocket

Correlación del **98.6 %** en apogeo: diferencia máxima de −0.81 % (3,291 m simulado vs. 3,318 m OpenRocket), validando el modelo de masa variable e integración de Steiner.

### Estrategia de validación (3 niveles)

1. **Coeficientes aerodinámicos:** SimSweep (SimScale) vs. módulo Aero-analysis.
2. **Masa y trayectoria:** Trinity 6-DOF vs. OpenRocket (herramienta independiente).
3. **Autoridad de control:** perfiles de respuesta angular del simulador 6-DOF vs. análisis de autoridad aerodinámica en MATLAB.

> **Nota metodológica:** la validación de esta iteración del proyecto es **exclusivamente computacional**, debido a restricciones de seguridad interna que congelaron la manufactura del motor de propelente sólido durante la Fase 3 del cronograma. Esta contingencia fue anticipada en la estrategia de ingeniería.

---

## Conclusiones

- **Estabilidad activa:** el controlador PID de tres canales retroalimentado por el EKF9 mantiene la inclinación del T-03 por debajo de **2.14°** durante todo el ascenso transónico en configuración de segunda etapa (0.178 cal.), validando la hipótesis central de la investigación.
- **Separación analógica:** la cascada NE555 es una solución robusta y determinista para la recuperación autónoma de la primera etapa, independiente de componentes programables.
- **Trinity 6-DOF:** correlación del 98.6 % con OpenRocket valida la fidelidad del simulador; la integración ZOH del controlador digital en el integrador RK45 continuo es numéricamente estable.
- **Conformidad normativa:** el diseño satisface de manera cuantificable las restricciones de IFT, TRA y marco legal mexicano aplicable.
- **SGPC:** el pipeline de visión artificial mantiene el enganche de objetivos ante oclusiones de hasta 15 cuadros, con latencia compatible con control de gimbal en tiempo real.

## Trabajo futuro propuesto

1. **Control adaptativo por ganancia programada (gain scheduling):** ganancias PID (Kp, Ki, Kd) interpoladas en función del número de Mach.
2. **Estimador de actitud con cuaterniones:** migrar el EKF9 de ángulos de Euler (susceptibles a gimbal lock en θ = ±90°) a cuaterniones unitarios.
3. **Integración GPS/INS en el EKF9:** activar la actualización GPS de altitud (`updateGPSAlt()`, ya implementada en `EKF9.cpp`) para reducir la deriva del estimador barométrico.

---

## Cronograma de actividades

| Fase | Actividades | Periodo |
|---|---|---|
| Fase 1 | Gestión de financiamiento, estado del arte, marco normativo AFAC/IFT, APIs SimScale | Enero–Febrero 2026 |
| Fase 2 | Modelado CAD, firmware Caronte V1, PCB secuenciadora 555, PlyPlanner, SimSweep | Marzo–Abril 2026 |
| Fase 3 | Manufactura mecánica, infusión VARTM del liner interno, validación cruzada 6-DOF, redacción del RPI | Mayo 2026 |

---

## Referencias clave

- Anderson, J. D. (2010). *Introduction to Flight*, 7ª ed. McGraw-Hill.
- Barrowman, J. S. (1966). *The practical calculation of the aerodynamic characteristics of slender finned vehicles*. NASA Technical Report.
- Grewal, M. S. & Andrews, A. P. (2014). *Kalman Filtering: Theory and Practice with MATLAB*, 4ª ed. Wiley.
- Jocher, G. et al. (2023). *YOLOv8: Real-time object detection*. Ultralytics.
- Ogata, K. (2010). *Ingeniería de Control Moderno*, 5ª ed. Pearson.
- Rao, G. V. R. (1958). *Exhaust Nozzle Contour for Optimum Thrust*. Jet Propulsion.
- Sutton, G. P. & Biblarz, O. (2017). *Rocket Propulsion Elements*, 9ª ed. Wiley.
- Zhang, Y. et al. (2022). *ByteTrack: Multi-object tracking by associating every detection box*. ECCV.
- Zipfel, P. H. (2007). *Modeling and Simulation of Aerospace Vehicle Dynamics*, 2ª ed. AIAA.

*(Lista completa de 20 referencias disponible en el documento original, incluyendo datasheets de STM32F405, ICM-45686, ADXL375, MS5611, NE555, IRLB8721PBF, y normativa NFPA 1127 / FAA Part 101 / IFT-CNAF.)*

---

## Metadatos del documento

| Campo | Valor |
|---|---|
| Institución | Universidad Marista de Guadalajara |
| Departamento | Ingeniería Aeroespacial |
| Tipo de documento | Reporte de Proyecto Integrador |
| Equipo | Orbital Dynamics |
| Proyecto | Trinity — Misión Meteorum |
| Páginas | 84 |
| Generado con | LaTeX (pdfTeX 1.40.27) |
| Fecha de creación del PDF | 18 de mayo de 2026 |

---

*Este README resume el contenido completo del Reporte de Proyecto Integrador "Misión Meteorum" (Tesina_PI-2026-I.pdf), incluyendo planteamiento del problema, marco teórico y normativo, metodología de ingeniería de detalle, resultados de simulación y conclusiones.*
