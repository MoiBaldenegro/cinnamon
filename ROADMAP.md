_# Cinnamon Framework - Product Backlog

## ETAPA 1: Infraestructura y Shared Kernel (Pasos 001-040)
**Objetivo:** Configurar el entorno de Rust, el workspace y los tipos de datos compartidos que cruzarán todo el sistema.

- [ ] **001.** Crear carpeta raíz `cinnamon-framework`
- [ ] **002.** Ejecutar `cargo init --workspace`
- [ ] **003.** Crear carpeta `packages/core-engine`
- [ ] **004.** Ejecutar `cargo new packages/core-engine --bin`
- [ ] **005.** Editar `Cargo.toml` raíz para incluir el miembro
- [ ] **006.** Añadir `thiserror` y `anyhow` al Core
- [ ] **007.** Crear `shared/mod.rs` en el Core
- [ ] **008.** Definir `enum CinnamonError` (Runtime, Config, IO)
- [ ] **009.** Implementar `std::fmt::Display` para `CinnamonError`
- [ ] **010.** Añadir crate `http` para tipos estandarizados
- [ ] **011.** Definir `struct HttpRequest` nativa
- [ ] **012.** Definir `struct HttpResponse` nativa (con status y body)
- [ ] **013.** Añadir `tracing` y `tracing-subscriber`
- [ ] **014.** Implementar `init_logger()` en `shared/logger.rs`
- [ ] **015.** Crear `shared/config.rs` con `dotenvy`
- [ ] **016.** Definir `CinnamonConfig` (port, host, etc.)
- [ ] **017.** Crear paquete `packages/ts-sdk` + `npm init -y`
- [ ] **018.** Instalar `typescript` y `reflect-metadata`
- [ ] **019.** Configurar `tsconfig.json` (activar `experimentalDecorators`)
- [ ] **020.** Crear `tsup.config.ts` para empaquetar el SDK
- [ ] **021.** Crear `src/index.ts` en el SDK
- [ ] **022.** Crear decorador `@Injectable` (vacío)
- [ ] **023.** Crear decorador `@Controller` (vacío)
- [ ] **024.** Crear ejemplo `examples/basic-api`
- [ ] **025.** Vincular SDK al ejemplo con `npm link`
- [ ] **026.** Crear `Makefile` con target `make build`
- [ ] **027.** Definir `struct ModuleMetadata` con `serde`
- [ ] **028.** Implementar conversión de `CinnamonError` a JSON
- [ ] **029.** Configurar `rust-toolchain.toml`
- [ ] **030.** Test: Logger imprime en colores
- [ ] **031-040.** Refactorización de tipos compartidos y manejo de punteros inteligentes (`Arc`, `Box`, etc.)

## ETAPA 2: El Runtime (V8 + Deno Core) (Pasos 041-090)
**Objetivo:** Ejecutar TypeScript desde Rust con alto rendimiento y aislamiento seguro.

- [ ] **041.** Crear `modules/runtime` con estructura hexagonal
- [ ] **042.** Definir trait `JsEnginePort`
- [ ] **043.** Añadir `deno_core` al proyecto
- [ ] **044.** Crear `DenoAdapter` en `infra/`
- [ ] **045.** Implementar `JsRuntime` en el adaptador
- [ ] **046.** Implementar `execute_script`
- [ ] **047.** Añadir `deno_ast` para transpilación
- [ ] **048.** Crear `loader.rs` para archivos `.ts`
- [ ] **049.** Implementar transpilador TS → JS
- [ ] **050.** Implementar caché de transpilación
- [ ] **051.** Configurar Source Maps
- [ ] **052.** Crear Macro para Ops personalizadas
- [ ] **053.** Implementar `op_print`
- [ ] **054.** Crear `bootstrap.js` embebido
- [ ] **055.** Inyectar `console.log` personalizado
- [ ] **056.** Conectar `op_print` con `tracing`
- [ ] **057.** Integrar `tokio`
- [ ] **058.** Implementar Event Loop asíncrono
- [ ] **059.** Crear `op_fetch_env`
- [ ] **060.** Implementar `op_read_file_sync`
- [ ] **061.** Manejo de errores de V8 estéticos y amigables
- [ ] **062.** Implementar `JsRuntime::load_module`
- [ ] **063.** Resolver importaciones relativas en JS
- [ ] **064.** Resolver importaciones de `node_modules`
- [ ] **065.** Implementar `op_sleep` (puente asíncrono)
- [ ] **066.** Limitar memoria del Isolate
- [ ] **067.** Capturar Uncaught Exceptions
- [ ] **068.** Implementar Graceful Shutdown
- [ ] **069.** Soporte para Top-level await
- [ ] **070.** Test: Ejecutar script TS que importa otro TS
- [ ] **071-090.** Optimizaciones de `v8::Isolate`, gestión de memoria y limpieza

## ETAPA 3: El Inyector de Dependencias (DI) (Pasos 091-150)
**Objetivo:** Construir el "cerebro" que gestiona instancias, scopes y dependencias entre clases de TypeScript.

- [ ] **091.** Crear `modules/injection/domain/graph.rs`
- [ ] **092.** Definir `DependencyNode`
- [ ] **093.** Implementar Algoritmo de Kahn (Topological Sort)
- [ ] **094.** Implementar detector de ciclos (DFS)
- [ ] **095.** Definir `enum Scope` (Singleton, Transient, Request)
- [ ] **096.** Crear trait `ContainerPort`
- [ ] **097.** Crear `MetadataScanner` en `infra/`
- [ ] **098.** Implementar `op_register_module`
- [ ] **099.** TS: Implementar lógica con `Reflect.getMetadata`
- [ ] **100.** Serializar metadatos del constructor en TS
- [ ] **101.** Recibir JSON en Rust y mapear a `DependencyNode`
- [ ] **102.** Crear `Registry` (mapa de instancias)
- [ ] **103.** Usar `Arc<RwLock<...>>` para el registro
- [ ] **104.** Implementar Factory de instancias
- [ ] **105.** Resolución de dependencias por Token
- [ ] **106.** Resolución de dependencias por Clase
- [ ] **107.** Implementar `useValue`
- [ ] **108.** Implementar `useFactory`
- [ ] **109.** Implementar `useClass`
- [ ] **110.** Soporte para Providers asíncronos
- [ ] **111.** Implementar hook `onModuleInit`
- [ ] **112.** Implementar hook `onModuleDestroy`
- [ ] **113.** Lógica de visibilidad (Exports / Modules)
- [ ] **114.** Validación de tipos en tiempo de arranque
- [ ] **115.** Inyectar el Logger en el proceso de DI
- [ ] **116-150.** Pruebas de estrés con grafos complejos, scopes y edge cases

## ETAPA 4: Routing y HTTP Server (Pasos 151-210)
**Objetivo:** Escuchar peticiones HTTP y conectarlas inteligentemente con los controladores escritos en TypeScript.

- [ ] **151.** Crear `modules/routing/domain/trie.rs`
- [ ] **152.** Implementar inserción en el Trie
- [ ] **153.** Implementar búsqueda de rutas
- [ ] **154.** Soporte para parámetros dinámicos (`:id`)
- [ ] **155.** Soporte para wildcards (`*`)
- [ ] **156.** Definir trait `HttpServerPort`
- [ ] **157.** Añadir crate `hyper`
- [ ] **158.** Crear `HyperAdapter`
- [ ] **159.** Implementar Service de Hyper
- [ ] **160.** Mapear `HyperRequest` → `CinnamonRequest`
- [ ] **161.** Integrar `serde_json` para el Body
- [ ] **162.** TS: Decorador `@Controller` completo
- [ ] **163.** TS: Decoradores `@Get`, `@Post`, `@Put`, `@Delete`, etc.
- [ ] **164.** TS: Decoradores `@Body`, `@Param`, `@Query`, `@Headers`
- [ ] **165.** Enviar mapa de rutas de TS a Rust
- [ ] **166.** Registrar rutas en el Trie de Rust
- [ ] **167.** Implementar Middlewares (Chain of Responsibility)
- [ ] **168.** Implementar Guards nativos
- [ ] **169.** Implementar Interceptors
- [ ] **170.** Manejo de CORS
- [ ] **171.** Manejo de archivos estáticos
- [ ] **172.** Compresión Gzip / Brotli
- [ ] **173.** Timeout global de peticiones
- [ ] **174.** Streaming de respuestas
- [ ] **175.** Integrar DI con Controllers (instanciar bajo demanda)
- [ ] **176-210.** Optimización del Router, benchmarks y mejoras de rendimiento

## ETAPA 5: CLI, Herramientas y Lanzamiento (Pasos 211-250)
**Objetivo:** Hacer que Cinnamon sea fácil de usar, profesional y listo para producción.

- [ ] **211.** Crear paquete CLI
- [ ] **212.** Usar `clap` para comandos
- [ ] **213.** Comando `cinnamon new`
- [ ] **214.** Plantilla de proyecto base
- [ ] **215.** Comando `cinnamon dev`
- [ ] **216.** Integrar `notify` para Watch Mode (hot reload)
- [ ] **217.** Reinicio en caliente del Isolate de V8
- [ ] **218.** Comando `cinnamon build`
- [ ] **219.** Empaquetar Rust + TS en un solo ejecutable
- [ ] **220.** Integrar Swagger / OpenAPI automático
- [ ] **221.** Generar OpenAPI desde tipos y decoradores de TS
- [ ] **222.** Implementar Health Checks
- [ ] **223.** Logs estructurados para producción (JSON)
- [ ] **224.** Soporte para HTTPS / TLS
- [ ] **225.** Documentar los Ports y la arquitectura hexagonal
- [ ] **226.** Publicar SDK en NPM
- [ ] **227.** Publicar CLI en Crates.io
- [ ] **228.** Crear Dockerfile base optimizado
- [ ] **229.** Crear ejemplos de Microservicios y proyectos reales
- [ ] **230.** README final + tutorial "Getting Started" completo
- [ ] **231-250.** Bug fixing intensivo, pulido de la CLI, pruebas end-to-end y **¡Lanzamiento oficial!**