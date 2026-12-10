# OpenCart Automation – Pruebas E2E

Proyecto personal de **automatización de pruebas End-to-End (E2E)** sobre una tienda demo de OpenCart. El objetivo es practicar la automatización de un flujo de compra como invitado, desde la selección de productos hasta la confirmación del pedido.

## Enlaces

- **Repositorio:** https://github.com/jeison-qa/opencart-automation
- **Reporte Serenity:** https://jeison-qa.github.io/opencart-automation/
- **Aplicación bajo prueba:** http://opencart.abstracta.us/

> El sitio utilizado es un entorno público de demostración. Su disponibilidad y comportamiento pueden cambiar.

## Tecnologías utilizadas

- Java 17
- Selenium WebDriver
- Serenity BDD 4.2.1
- Patrón Screenplay
- Cucumber y Gherkin
- Gradle
- JUnit 5
- Git y GitHub
- GitHub Actions y GitHub Pages

## Alcance del escenario automatizado

Actualmente se automatiza un escenario principal de compra como invitado (*Guest Checkout*):

1. Abrir la tienda OpenCart.
2. Agregar los productos **MacBook** e **iPhone** al carrito.
3. Acceder y visualizar el carrito.
4. Iniciar el proceso de compra como invitado.
5. Completar los datos de facturación de prueba.
6. Continuar con las opciones predeterminadas de envío y pago.
7. Confirmar el pedido.
8. Verificar el mensaje de confirmación: `Your order has been placed!`.

El escenario está definido en:

`src/test/resources/features/compra_completa.feature`

Los productos y los datos de prueba se organizan en la sección `Examples` del escenario.

## Estructura del proyecto

```text
opencart-automation/
├── .github/
│   └── workflows/
│       └── e2e.yml
├── evidencias/
│   └── reporte-serenity/
├── gradle/
├── src/
│   └── test/
│       ├── java/
│       │   └── opencart/
│       │       ├── questions/
│       │       ├── stepdefinitions/
│       │       ├── tasks/
│       │       └── ui/
│       └── resources/
│           └── features/
│               └── compra_completa.feature
├── build.gradle
├── gradlew
├── gradlew.bat
├── serenity.properties
└── settings.gradle
```

La organización separa las tareas del actor, los localizadores de interfaz, las preguntas o validaciones y las definiciones de pasos.

## Requisitos previos

- JDK 17 o superior.
- Google Chrome actualizado.
- Git.
- Conexión a Internet para descargar dependencias y acceder al sitio demo.

El repositorio incluye Gradle Wrapper, por lo que no es necesario instalar Gradle manualmente. Selenium Manager se encarga de gestionar el controlador del navegador.

## Cómo ejecutar las pruebas

### 1. Clonar el repositorio

```bash
git clone https://github.com/jeison-qa/opencart-automation.git
cd opencart-automation
```

### 2. Ejecutar en Windows

Desde PowerShell o CMD:

```powershell
.\gradlew.bat clean test
```

### 3. Ejecutar en Linux o macOS

```bash
chmod +x gradlew
./gradlew clean test
```

Para ejecutar Chrome en modo headless:

**Windows**
```powershell
.\gradlew.bat clean test -Dheadless.mode=true
```

**Linux o macOS**
```bash
./gradlew clean test -Dheadless.mode=true
```

Si la ejecución finaliza correctamente, Gradle mostrará `BUILD SUCCESSFUL`.

## Evidencia del reporte

La siguiente captura corresponde al resumen de una ejecución de Serenity BDD. En ella se observa el resultado registrado para el escenario automatizado.

![Reporte de Serenity BDD](docs/images/serenity-report.jpg)

## Reporte de pruebas con Serenity BDD

Al finalizar la ejecución se genera un reporte HTML en:

```text
target/site/serenity/index.html
```

Abre ese archivo en un navegador para consultar el resultado y el detalle de los pasos registrados por Serenity.

También se incluye evidencia de una ejecución anterior en:

```text
evidencias/reporte-serenity/
```

El reporte local se regenera al ejecutar las pruebas. La evidencia versionada corresponde a una ejecución documentada y puede no representar la ejecución más reciente.

**Reporte publicado:** https://jeison-qa.github.io/opencart-automation/

## Integración continua con GitHub Actions

El workflow está definido en `.github/workflows/e2e.yml`.

Se ejecuta ante eventos de *push* a `main`, *pull requests* y también puede iniciarse manualmente desde la pestaña **Actions** de GitHub.

El flujo configura Java 17, ejecuta las pruebas en modo headless y genera el reporte de Serenity. En ejecuciones por *push*, intenta publicar el reporte en GitHub Pages. La publicación depende de que el workflow finalice y de que GitHub Pages esté habilitado y configurado en el repositorio.

Para revisar una ejecución:

1. Abre el repositorio en GitHub.
2. Selecciona la pestaña **Actions**.
3. Ingresa a la ejecución que deseas consultar.
4. Revisa los pasos y el resultado del trabajo.

## Parámetros opcionales

Puedes modificar el comportamiento de la ejecución mediante propiedades de Gradle:

| Parámetro | Descripción |
|---|---|
| `-Dheadless.mode=true` | Ejecuta Chrome sin mostrar la ventana. |
| `-Dopencart.base.url=https://otro-host/` | Permite indicar otra URL para la tienda. |
| `-Dcucumber.filter.tags="@e2e"` | Filtra los escenarios por etiqueta. |
| `-Dwebdriver.wait.for.timeout=20000` | Ajusta el tiempo de espera de elementos en milisegundos. |

Ejemplo:

```bash
./gradlew clean test -Dheadless.mode=true
```

## Resultado documentado y alcance actual

En las conclusiones del proyecto se registra una ejecución exitosa del escenario el **24 de octubre de 2026**, con una duración aproximada de **55 segundos** en el entorno indicado en ese documento.

El alcance actual se limita a un escenario de camino feliz con las opciones predeterminadas de envío y pago. La validación explícita principal comprueba el mensaje final de confirmación. No se deben interpretar estos resultados como cobertura completa de todos los flujos de compra de OpenCart.

## Mejoras futuras

- Incorporar escenarios negativos para campos obligatorios y datos inválidos.
- Validar subtotales, costos de envío y total del pedido.
- Ampliar la cobertura a otros productos y variaciones del checkout.
- Evaluar ejecuciones en diferentes navegadores.
- Fortalecer las validaciones de cada etapa del proceso de compra.

---

**Proyecto de práctica personal para fortalecer habilidades en automatización de pruebas de software.**
