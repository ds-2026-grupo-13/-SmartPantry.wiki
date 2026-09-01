La arquitectura Monolito en capas basado en ABP Application (Layered) es un enfoque de diseño de software donde el programa se organiza en varias capas independientes, cada una con su propia responsabilidad, la modificación de una capa no afecta a las demás

- Un único backend desplegable, un repositorio y un pipeline: Mantenemos todo el backend junto: trabajamos sobre un solo repositorio de código y usamos un único pipeline de integración/despliegue para subir la aplicación en un solo bloque.

- Separación lógica entre Presentación, Aplicación, Dominio e Infraestructura: Organizamos el código en cuatro capas bien diferenciadas por responsabilidad, asegurando que la interfaz, la lógica de negocio, el modelo y los accesos a datos no se mezclen.

- Application coordina casos de uso; Domain contiene el modelo y las reglas; EntityFrameworkCore resuelve persistencia; HttpApi/Host expone la API; Angular implementa la interfaz. Cada parte del proyecto tiene un rol claro: 
   * Domain: Define las entidades y las reglas del negocio puro.
   * Application: Orquesta los flujos de trabajo y casos de uso.
   * EntityFrameworkCore: Maneja el guardado y la consulta de datos en la base.
   * HttpApi / Host: Publica los endpoints HTTP (API REST) que consumen los clientes.
   * Angular: Construye la interfaz de usuario en el frontend.

- No se utilizan microservicios ni módulos desplegables de manera independiente:Elegimos una arquitectura monolítica; no dividimos el sistema en servicios aislados ni paquetes que requieran despliegues por separado.

- Ventaja principal: menor complejidad para desarrollar, probar y desplegar durante la cursada:El mayor beneficio es la simplicidad operativa: es mucho más rápido y directo programar, correr pruebas y hacer despliegues continuos sin lidiar con la sobrecarga de múltiples entornos o servicios distribuidos.

- Riesgo principal: acoplamiento interno si no se respetan las responsabilidades de cada capa: El principal punto de cuidado es que, al estar todo en el mismo proyecto, es fácil caer en dependencias cruzadas indebidas si nos descuidamos y violamos los límites entre capas.


Diagrama de componentes:
```mermaid
graph TD
    subgraph Frontend ["Frontend (Presentación)"]
        Angular["Angular SPA"]
    end

    subgraph BackendMonolith ["Backend Monolito (ASP.NET Core / ABP)"]
        HttpApi["HttpApi / Host"]
        Application["Application Layer"]
        Domain["Domain Layer"]
        EFCore["EntityFrameworkCore Layer"]
    end

    subgraph Persistencia ["Almacenamiento"]
        DB[(Base de Datos SQL Server)]
    end

    subgraph Externo ["Servicios Externos"]
        OFF["Open Food Facts API v3"]
    end

    Angular -->|Llamadas HTTP REST| HttpApi
    HttpApi --> Application
    Application --> Domain
    Application --> EFCore
    EFCore --> Domain
    EFCore -->|ADO.NET / SQL| DB
    EFCore -->|HTTP Client / Integración| OFF
```

Diagrama de despliegue:
```mermaid
graph LR
    subgraph ClienteNode ["Dispositivo / Navegador del Usuario"]
        Browser["Navegador Web\n(Angular App)"]
    end

    subgraph AppServerNode ["Servidor de Aplicación"]
        AppServer["ASP.NET Core & ABP Host\n(Monolito en capas)"]
    end

    subgraph DBServerNode ["Servidor de Base de Datos"]
        DBServer["Motor SQL Server"]
    end

    subgraph ExternalNode ["Infraestructura Externa"]
        OFFServer["Open Food Facts API"]
    end

    Browser -- "HTTPS" --> AppServer
    AppServer -- "TCP / SQL Connection" --> DBServer
    AppServer -- "HTTPS (REST)" --> OFFServer

   