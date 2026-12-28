# java-app-facturas

Aplicación educativa de consola en Java para crear una factura, introducir productos y cantidades, y mostrar el detalle con sus importes y total. Es un ejercicio de programación orientada a objetos; no es un sistema de facturación fiscal ni una aplicación de producción.

## Tecnologías

- Java y biblioteca estándar: `Scanner`, `Date`, `SimpleDateFormat` y `StringBuilder`.
- Clases y encapsulamiento, composición de objetos y arreglos.
- Compilación directa con el JDK, sin Maven, Gradle ni dependencias externas.
- GitHub Actions para comprobar la compilación con Java 17 (Temurin).

## Funcionalidades

- Cliente con nombre y NIF; la demostración utiliza un cliente predefinido.
- Productos con código incremental, nombre y precio.
- Ítems con cantidad y cálculo de importe (`cantidad × precio`).
- Factura con folio incremental, descripción, fecha y hasta 12 ítems en memoria.
- Cálculo del total y generación de un detalle textual con fecha formateada.
- La clase principal solicita la descripción y exactamente cinco productos por consola.

No hay base de datos, persistencia, interfaz gráfica, exportación a PDF ni pruebas automatizadas. Los importes se calculan con `double`; la entrada numérica depende de la configuración regional de `Scanner` y no dispone de validación interactiva.

## Estructura

```text
.
├── appfacturas/
│   ├── EjemploFactura.java       # Punto de entrada
│   └── modelo/
│       ├── Cliente.java          # Nombre y NIF
│       ├── Producto.java         # Código, nombre y precio
│       ├── ItemFactura.java      # Producto, cantidad e importe
│       └── Factura.java          # Ítems, total y detalle
├── .github/workflows/ci.yml      # Comprobación de compilación
├── .gitignore
├── CHANGELOG.md
├── LICENSE
└── README.md
```

Los paquetes declarados son `org.dair.appfacturas` y `org.dair.appfacturas.modelo`. Aunque los fuentes están directamente bajo `appfacturas/`, `javac -d out` genera la jerarquía de paquetes correcta.

## Requisitos

- JDK 17 para reproducir el entorno de CI (`java` y `javac` en el PATH).
- Git para clonar el repositorio.
- Terminal con `find` (Linux, macOS o Git Bash en Windows) para los comandos siguientes.

## Compilar y ejecutar

```bash
git clone https://github.com/Keviin010/java-app-facturas.git
cd java-app-facturas
javac -encoding UTF-8 -d out $(find . -name "*.java")
java -cp out org.dair.appfacturas.EjemploFactura
```

Introduce la descripción de la factura y, para cada uno de los cinco productos, su nombre, precio y cantidad. Al finalizar se imprime el detalle y el gran total. Usa el separador decimal que corresponda a la configuración regional de Java. Los datos se mantienen únicamente durante la ejecución.

También puedes importar los fuentes en un IDE y ejecutar `org.dair.appfacturas.EjemploFactura` con un JDK configurado. No se necesita un servidor ni configurar credenciales.

## Integración continua

El workflow de GitHub Actions se ejecuta en `push` y `pull_request`, configura Temurin 17 y compila todos los archivos Java con `javac`. No ejecuta la demostración interactiva ni una suite de pruebas, porque el repositorio no incluye pruebas automatizadas.

## Flujo de ramas

- `main`: rama por defecto; los cambios se proponen mediante pull requests.
- `develop`: base de integración para el desarrollo.
- `feature/*`: ramas de trabajo creadas desde `develop`, con PR de vuelta a `develop`.
- `mantenimiento/readme-profesional`: documentación y configuración de mantenimiento de esta entrega.

Antes de integrar cambios, revisa el diff y el resultado del CI. La existencia de una rama no implica que sus cambios estén fusionados en `main`.

## Versionado

Se utiliza [versionado semántico](https://semver.org/lang/es/): `MAJOR.MINOR.PATCH`. La versión inicial documentada es `0.1.0`, en etapa de desarrollo. Consulta [CHANGELOG.md](CHANGELOG.md) para el historial. Un borrador de release no constituye una publicación.

## Licencia

Distribuido bajo la [licencia MIT](LICENSE), ya incluida en el repositorio.

## Autor

Kevin Royo — [Keviin010](https://github.com/Keviin010).
