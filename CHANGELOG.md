# Changelog

Todos los cambios importantes del proyecto se anotan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa
[Versionado Semántico](https://semver.org/lang/es/). Las versiones son las de los paquetes
`org.printscript:*`, no las del lenguaje: todas las versiones desde la 1.1.0 implementan
PrintScript 1.0 y 1.1.

Las notas de cada GitHub Release salen de la sección de su versión en este archivo; un tag sin
sección no se publica (ver "Versiones y releases" en el README).

> La 1.0.0 se cerró antes de que el proyecto usara tags: su fecha es la del merge que la completó
> en `main` (`6916f79`). La 1.1.0 se completó el 27/09 (`50d833c`) y se publicó el 19/10 con el tag
> `v1.1.0`, el primero del proyecto.

## [2.0.0] - 2026-11-29

### Cambiado

- **Incompatible:** `common` se separa en tres módulos (ADR-024): `source` (`Position`,
  `PrintScriptException`), `token` (`Token`, `TokenType`) y `ast` (los nodos, `Program` y
  `ASTVisitor`). `Environment` pasa a `org.printscript.interpreter.scope` y `LanguageVersion` a
  `org.printscript.runner`. El artefacto `org.printscript:common` deja de publicarse.
- **Incompatible:** los módulos no saben de versiones del lenguaje (ADR-025). El parser se arma con
  una `ParserGrammar` hecha de `GrammarFeature` (`CORE`, `BOOLEANS`, `CONSTANTS`, `CONDITIONALS`) y
  el intérprete con el `BuiltinFunctions` que se le pase; `LanguageVersion`, en el runner, dice qué
  trae cada versión. Se van `ParserGrammar.forVersion`, `BuiltinFunction.since()` y los
  constructores que recibían la versión. En 1.0, `readInput` falla con "Unknown function".
- **Incompatible:** las reglas del formatter y del linter se registran con su clave en un solo
  lugar (`FormattingRules` y `LintRules`) y se activan desde un `RuleConfig` (módulo `rules`), que
  reemplaza a `AnalyzerConfig` y a la clase de configuración del formatter (ADR-026). Agregar una
  regla es su clase más una línea en el registro.
- **Incompatible:** el formatter recorre el AST y toma los espacios del código original, como
  rustfmt (ADR-029). `Formatter` pasa a ser `format(Iterator<Statement>, SourceText, Writer)` y las
  reglas deciden el espacio de cada brecha del AST (`Gap` con su `GapKind`: antes del `:` de una
  declaración, entre dos sentencias). Hay un solo formateador para la CLI y el TCK: sin reglas
  devuelve el código igual, y una regla que no está en la configuración no lo toca. Sin
  configuración, la CLI usa un estilo por defecto con las reglas de la consigna. La salida ya no
  agrega un salto de línea al final y respeta los números y las comillas como están escritos.
  `newlineBeforePrintln` (líneas antes del `println`) y `line-breaks-after-println` (después) pasan
  a ser reglas distintas, y `mandatory-line-break-after-statement` también corta después de un
  `if`.
- **Incompatible:** el linter recorre el árbol con `Node.children()` en vez de un visitor (ADR-027)
  y no tiene estado. `LintRule` se reemplaza por dos tipos de regla: `NodeRule<N>` revisa los nodos
  de un tipo de a uno (`nodeType()` y `onEnter`), y `ProgramRule` necesita el programa entero
  (`onExit` devuelve otra regla, inmutable, que sabe una sentencia más, y `onFinish` da las
  violaciones). Ninguna regla pregunta con `instanceof` qué nodo le llegó.
- **Incompatible:** `StaticAnalyzer.analyze(Iterator<Statement>)` devuelve las violaciones de una
  vez, ordenadas por posición. Se van `getViolations()` y el constructor de `StaticAnalyzerImpl`
  que recibía un `Supplier` de reglas: el mismo analyzer sirve para cualquier cantidad de
  programas.
- **Incompatible:** `Violation` es un record con la regla que la encontró, el mensaje y la
  posición. `rule` es la clave con la que se activa la regla en la configuración
  (`activeNamingConvention`, `activeComplexPrintln`, `activeComplexReadInput`,
  `activeUnusedVariables`). `Severity` se va: todo lo que encuentra el linter es una advertencia,
  porque solo lee código que el semántico ya aceptó.
- **Incompatible:** `RuleRegistry.with(...)` pide el tipo de valor de la regla (`RuleValue`).
- **Incompatible:** los paquetes se compilan con Java 21, así que hace falta Java 21 o más nueva
  para usarlos.
- Los avisos de nombres y de variables sin usar marcan el nombre, no la declaración entera.
- La regla de argumentos de `println` y `readInput` revisa todos los argumentos y marca el que es
  una expresión.
- `AnalysisService` le pasa al linter cada sentencia apenas la chequea el semántico, sin cargar el
  programa entero.
- El AST tiene un nodo `Block` para los bloques `{ }` y un nodo `GroupExpression` para los
  paréntesis, y `Program` deja de ser un nodo. `ASTVisitor` suma `visitBlock` y `visitGroup`.
  `NumberLiteral` y `StringLiteral` guardan el literal tal como se escribió (`getLexeme()`).
- **Incompatible:** `Violation` pasa de `org.printscript.common.linterViolations` a
  `org.printscript.analyzer.violation`, `NamingConvention` pasa a `org.printscript.analyzer.rule` y
  `AnalyzerConfig` (antes en `org.printscript.common.configs`) se reemplaza por `RuleConfig`. Por eso
  la próxima versión es la 2.0.0 (ADR-014, ADR-026).
- **Incompatible:** el lexema de un `STRING_LITERAL` incluye las comillas, tal como está en el
  código; el parser saca el valor de adentro.
- El linter funciona con reglas (`LintRule`) registradas en `LintRules`, y `StaticAnalyzerImpl`
  acepta una fábrica de reglas propias (ADR-015).
- La configuración se lee con Jackson en lugar de Gson. Solo acepta JSON estándar (Gson también
  aceptaba comentarios, comillas simples y claves sin comillas), y un JSON mal formado lanza
  `IllegalArgumentException`.
- `analyzer` ya no depende de `lexer` ni de `parser`.
- Checkstyle usa la indentación de google-java-format y un warning hace fallar el build.
- CI y CD son un solo workflow: lo que se publica sale del mismo build que corrió los tests.
- Los git hooks se configuran solos (`core.hooksPath`) la primera vez que se compila, salvo que
  ya haya otro `core.hooksPath` configurado.
- El ADR del Strategy del lexer, que estaba duplicado como ADR-004, pasa a ser el ADR-013.

### Agregado

- 5 reglas de estilo propias para el código Java, compartidas por Spotless (que las arregla) y
  Checkstyle (que las verifica), definidas una sola vez en `buildSrc` (ADR-028).
- La regla `maxOneSpaceBetweenTokens` del formatter (como mucho un espacio entre tokens).
- `SourceText` (módulo `source`): el código original, que se graba mientras lo lee el lexer. El
  formatter lo recorre con un cursor para reproducir los espacios que el AST no guarda.
- Los casos de formatter del TCK corren en el build (`FormatterGoldenTest`), junto con las
  propiedades que chequea rustfmt: formatear la salida no la cambia, sin reglas no cambia nada y
  solo cambian los espacios.
- `LexerFactory` en el módulo `lexer`, con el vocabulario de PrintScript en un solo lugar.
- Lockfiles de dependencias (`gradle.lockfile`), checksum del Gradle wrapper y descarga automática
  de la JDK 21 si no está instalada.
- Este CHANGELOG.
- Las herramientas describen sus reglas: `RuleRegistry.definitions()` devuelve una
  `RuleDefinition` por regla (clave propia, alias del TCK, `RuleValue` y las claves que lee como
  parámetro). `AnalysisService.rules()` y `FormattingService.rules()` las exponen, y
  `AnalysisService.defaultRules()` da las reglas del linter que se usan por defecto. Sirve para
  que quien guarda la configuración de cada usuario sepa qué reglas existen sin copiarlas.
- Los casos de linter del TCK corren en el build (`LinterTckTest`).

### Arreglado

- La posición de un `if` terminaba en el token siguiente al bloque en vez de en su `}`.
- El formatter de la CLI cambiaba el programa: sacaba los paréntesis (`(1 + 2) * 3` salía
  `1 + 2 * 3`) y escribía todos los strings con comillas dobles (`'dijo "hola"'` salía
  `"dijo "hola""`, que no compila).
- Un valor del tipo equivocado en la configuración del formatter o del linter
  (`"indentSize": "cuatro"`) ahora es un error con el nombre de la clave.
- `getViolations()` repetía los avisos de variables sin usar si se llamaba más de una vez.
- La regla de nombres rechazaba nombres válidos con dígitos o siglas (`value1`, `var1`, `myURL`).
- `"namingConventionFormat": null` en la configuración del linter terminaba en un
  `NullPointerException`.
- El valor de una declaración se lee antes de declararla, como en el semántico:
  `let x: number = x + 1;` adentro de un bloque ya no deja como sin usar a la `x` de afuera.
- `./gradlew :cli:run` sin argumentos no podía leer el menú interactivo: Gradle no le pasaba stdin.
- Documentación desactualizada: README, `docs/analyzer.md`, `docs/ast.md`, `docs/tck.md` y ADR-005.

### Eliminado

- La dependencia a Gson.

## [1.1.0] - 2026-10-19

### Agregado

- PrintScript 1.1: `const`, tipo `boolean`, `if`/`else`, `readInput` y `readEnv` (#46, #47, #48,
  #51, #52).
- Versión del lenguaje elegible (`--version 1.0|1.1`) en el parser, el semántico y el intérprete
  (#45).
- Formatter: reglas para `if` (#49) y estrategia en streaming con reglas aisladas para el TCK (#55).
- Linter: regla de argumento simple en `readInput` (#54).
- Publicación de los módulos en GitHub Packages (#53, #56).

## [1.0.0] - 2026-09-08

### Agregado

- Lexer, parser (Pratt parsing con parselets), intérprete con análisis semántico, formatter, linter
  y CLI para PrintScript 1.0.
- Procesamiento en streaming: el lexer y el parser son iteradores, y el intérprete ejecuta sentencia
  por sentencia.
- Spotless, Checkstyle, PMD, git hooks, CI y CD con GitHub Actions.
