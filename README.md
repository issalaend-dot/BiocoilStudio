<p align="center">
  <img src="icon.png" alt="BioCoil Studio Icon" width="96" height="96">
</p>

<h1 align="center">BioCoil Studio · Serpentín de enfriamiento</h1>

<p align="center">
  Aplicación interactiva de diseño térmico e hidráulico de un serpentín helicoidal para biorreactores aeróbicos. Funciona <strong>100 % en el cliente</strong> (sin backend ni conexión a internet) con cálculo en tiempo real, plano técnico en sección interactivo, análisis de sensibilidad y verificación contra el <strong>Problema 9.13 de Doran (2013)</strong>.
</p>

<p align="center">
  <a href="https://biocoilstudio.web.app"><strong>🌐 Abrir aplicación web en vivo (Firebase Hosting)</strong></a>
</p>

---

## Descarga directa (Web, Escritorio y Móvil)

* **Versión Web (sin instalación):** [https://biocoilstudio.web.app](https://biocoilstudio.web.app)
* **HTML autónomo (descarga directa):** [Descargar `index.html`](https://raw.githubusercontent.com/issalaend-dot/BiocoilStudio/main/index.html) *(clic derecho → Guardar enlace como...)*
* **Instaladores multiplataforma (descarga directa en 1 clic):**
  * **Windows (64 bits):** [Descargar `BioCoil-Windows.zip`](https://github.com/issalaend-dot/BiocoilStudio/releases/download/v1.2.0/BioCoil-Windows.zip) — descomprimir y ejecutar `BioCoil Studio.exe`.
  * **macOS (Apple Silicon / Intel):** [Descargar `BioCoil-macOS.zip`](https://github.com/issalaend-dot/BiocoilStudio/releases/download/v1.2.0/BioCoil-macOS.zip) — descomprimir y arrastrar `BioCoil Studio.app` a *Aplicaciones* (abrir con *clic derecho → Abrir* la primera vez).
  * **Android:** [Descargar `app-debug.apk`](https://github.com/issalaend-dot/BiocoilStudio/releases/download/v1.2.0/app-debug.apk) — instalación directa en dispositivos Android.
  * **iPhone (iOS):** [Descargar `BioCoil-iPhone-sin-firmar.ipa`](https://github.com/issalaend-dot/BiocoilStudio/releases/download/v1.2.0/BioCoil-iPhone-sin-firmar.ipa) (instalable vía Sideloadly) o acceso directo desde Safari en [https://biocoilstudio.web.app](https://biocoilstudio.web.app) (*Compartir → Agregar a inicio*).

---

## Capacidades de ingeniería y características

* **Balance térmico completo:**
  * Cálculo de entalpía de reacción ($\Delta H_r$) por tres métodos: combustión ($Y$ en C-mol/mol), valor directo ($\text{kJ/mol}$) o balance elemental del sustrato (glucosa, sacarosa, glicerol, etanol, metanol).
  * Calor metabólico ($Q_{\text{rxn}}$) y potencia de agitación aireada ($P_g$) mediante correlación de **Michel–Miller** o lectura de la curva $P_g/P_0$ (**Doran Fig. 8.32**), más tasa de calentamiento adiabático ($\text{d}T/\text{d}t$) ante falla de enfriamiento.
* **Transferencia de calor e hidráulica del serpentín:**
  * Propiedades termofísicas del agua interpoladas localmente ($0\text{–}60\text{ °C}$), régimen interno con correlación de **Gnielinski**, factor de curvatura helicoidal y corrección de **Ito**.
  * Coeficiente externo ($h_o$) según **Doran Fig. 9.17** y cálculo iterativo del coeficiente global $U$ considerando conductividad térmica de pared ($k$) dependiente de la temperatura y factor de ensuciamiento ($R_f$).
  * Dimensionamiento de área ($A$), longitud ($L$), número de vueltas ($N$), altura ocupada, nivel de líquido ($H_L$), circuitos en paralelo y caída de presión ($\Delta P$).
* **Plano en sección interactivo (`Lámina 4`):**
  * Esquema 2D a escala con cotas dinámicas ($D_i$, $H_t$, $H_l$, $D_c$, paso $p$, altura $N\cdot p$), animación de impulsores y flujo de refrigerante, control deslizante de temperatura del cultivo y selector de 16 componentes internos.
* **Validación y diagnóstico:**
  * Verificaciones automáticas de congruencia geométrica e hidráulica (sumersión del serpentín, holgura respecto al impulsor, velocidad del agua entre $0.5$ y $2.5\text{ m/s}$ y caudal disponible).
  * Tabla comparativa contra los resultados publicados del **Problema 9.13 de Doran (2013)** y casos precargados (*Caso base*, *Doran 9.13*, *Alta densidad*).
  * Análisis de sensibilidad ($\pm 30\text{ \%}$) sobre variables clave, exportación de memoria de cálculo en `.txt` y modo de inversión de alto contraste.

---

## Estructura del proyecto

```text
BiocoilStudio/
├── index.html                  # Aplicación autocontenida (motor de cálculo, UI y plano SVG)
├── icon.png                    # Ícono oficial de la aplicación
├── main.js                     # Ventana nativa de escritorio (Electron)
├── package.json                # Dependencias y metadatos de empaquetado
└── .github/
    └── workflows/
        └── build.yml           # Pipeline CI/CD para Windows, macOS, Android e iOS
