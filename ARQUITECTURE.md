src/
├── packages/
│   ├── core-engine/                # [RUST] El Corazón del Framework
│   │   ├── src/
│   │   │   ├── shared/             # Kernel Compartido (Tipos comunes)
│   │   │   │   ├── mod.rs          
│   │   │   │   ├── request.rs      # Estructura HttpRequest nativa
│   │   │   │   └── response.rs     # Estructura HttpResponse nativa
│   │   │   │
│   │   │   ├── modules/            # Módulos Autónomos (Hexagonales)
│   │   │   │   ├── runtime/        # Gestión de V8 / JS Execution
│   │   │   │   │   ├── domain/     # Lógica de Event Loop
│   │   │   │   │   ├── application/# JsEnginePort (Trait)
│   │   │   │   │   └── infra/      # DenoAdapter / V8Adapter
│   │   │   │   │
│   │   │   │   ├── injection/      # Gestión de Dependencias (DI)
│   │   │   │   │   ├── domain/     # Grafo de dependencias y Scopes
│   │   │   │   │   ├── application/# ContainerPort (Trait)
│   │   │   │   │   └── infra/      # MetadataParserAdapter (TS -> Rust)
│   │   │   │   │
│   │   │   │   └── routing/        # Gestión de Rutas y HTTP
│   │   │   │       ├── domain/     # Algoritmo Trie / Matching logic
│   │   │   │       ├── application/# HttpServerPort / RouterPort
│   │   │   │       └── infra/      # HyperAdapter (Network layer)
│   │   │   │
│   │   │   └── main.rs             # Composition Root (Orquestador)
│   │   └── Cargo.toml
│   │
│   ├── ts-sdk/                     # [TS] Lo que el desarrollador instala
│   │   ├── src/
│   │   │   ├── decorators/         # @Injectable, @Controller, @Get
│   │   │   ├── common/             # Interfaces de usuario y Tokens
│   │   │   ├── bridge/             # Comunicación FFI con el Core de Rust
│   │   │   └── index.ts            # Entry point del SDK
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   └── cli/                        # [RUST] Herramienta de línea de comandos
│       ├── src/                    # Comandos: 'new', 'dev', 'build'
│       └── Cargo.toml
│
├── examples/                       # Playground y Tests de Integración
│   └── basic-api/                  # Proyecto ejemplo usando TomateFramework
│       ├── src/
│       │   ├── app.module.ts
│       │   └── main.ts             # TomateFactory.create(AppModule)
│       └── package.json
│
├── scripts/                        # Automatización de compilación y setup
├── .gitignore
├── Cargo.toml                      # Definición de Workspace de Rust
├── package.json                    # Definición de Workspace de NPM/PNPM
└── README.md