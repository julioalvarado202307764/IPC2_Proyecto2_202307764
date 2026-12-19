# Sistema de Control de Drones

Aplicación web desarrollada en **ASP.NET Core MVC (.NET 8)** para coordinar escuadrones de drones que forman mensajes por medio de luces. El sistema carga la configuración desde un archivo XML, calcula el **tiempo óptimo** de transmisión de cada mensaje, simula el vuelo segundo a segundo, genera gráficas con Graphviz y exporta los resultados a XML.

> **Proyecto 2 – Introducción a la Programación y Computación 2 (IPC2)**
> Escuela de Ingeniería en Ciencias y Sistemas, Facultad de Ingeniería, Universidad de San Carlos de Guatemala
> 1er. Semestre 2026

| | |
|---|---|
| **Estudiante** | Julio Eduardo Gustavo Alvarado Ramirez |
| **Carnet** | 202307764 |
| **Repositorio** | <https://github.com/julioalvarado202307764/IPC2_Proyecto2_202307764> |

---

## Características

- **Carga de archivos XML** con drones, sistemas de drones y mensajes.
- **Gestión de drones**: listado ordenado alfabéticamente y alta de nuevos drones con validación de nombres únicos.
- **Gráfica de sistemas**: visualización de sistemas → drones → alturas/letras con Graphviz.
- **Gestión de mensajes**: listado ordenado, decodificación del texto del mensaje y cálculo del tiempo óptimo.
- **Simulación de vuelo** segundo a segundo (`Subir`, `Bajar`, `Esperar`, `Emitir luz`) en formato tabla.
- **Gráfica de instrucciones** de cada mensaje (una caja por segundo, enlazadas en secuencia).
- **Modo inverso**: genera un nuevo mensaje con el nombre y las instrucciones invertidas, y lo simula.
- **Descarga de salida XML** con el resultado de la simulación de todos los mensajes.
- **Inicialización del sistema**: borra toda la información cargada en memoria.
- **Estructuras de datos propias**: todas las colecciones son listas enlazadas implementadas a mano (sin `List<T>`, arreglos genéricos ni colecciones prefabricadas).

## Tecnologías

- C# / .NET 8 (`net8.0`)
- ASP.NET Core MVC con vistas Razor
- Bootstrap (incluido en `wwwroot/lib`)
- [Viz.js 2.1.2](https://github.com/mdaines/viz.js) (cargado por CDN) para renderizar las gráficas Graphviz en el navegador
- `System.Xml` (`XmlDocument`) para leer y escribir XML

## Requisitos

- [.NET SDK 8.0](https://dotnet.microsoft.com/download/dotnet/8.0) o superior
- Un navegador moderno
- Conexión a internet (las gráficas usan Viz.js desde `cdnjs.cloudflare.com`)

## Instalación y ejecución

```bash
# 1. Clonar el repositorio
git clone https://github.com/julioalvarado202307764/IPC2_Proyecto2_202307764.git
cd IPC2_Proyecto2_202307764

# 2. Restaurar dependencias y compilar
dotnet build

# 3. Ejecutar
dotnet run --launch-profile https
```

La aplicación queda disponible en:

- `https://localhost:7271`
- `http://localhost:5079`

También puedes abrir `Proyecto2.sln` en Visual Studio y ejecutarla con **F5**.

> Si el navegador muestra una advertencia por el certificado HTTPS de desarrollo, ejecuta `dotnet dev-certs https --trust` o usa el perfil `http`.

## Uso

1. Entra al **Panel de Control** (`/`).
2. Pulsa **Cargar Archivo XML** y selecciona tu archivo de configuración.
3. Usa el resto de opciones:

| Opción | Descripción |
|---|---|
| **Cargar Archivo XML** | Sube y procesa el XML de configuración. |
| **Inicializar Sistema** | Limpia toda la memoria del sistema (pide confirmación). |
| **Gestión de Drones** | Lista los drones y permite agregar uno nuevo. |
| **Gráfica de Sistemas** | Dibuja los sistemas de drones con sus alturas y letras. |
| **Gestión de Mensajes** | Lista los mensajes; desde aquí puedes ver las instrucciones (simulación) o simular el modo inverso. |
| **Descargar Salida XML** | Descarga `salida.xml` con la simulación de todos los mensajes. |
| **Ayuda e Información** | Datos del desarrollador y enlace al repositorio. |

> Los datos se guardan **solo en memoria**: al reiniciar la aplicación hay que volver a cargar el XML.

## Formato del XML de entrada

La estructura que espera el procesador es la siguiente:

```xml
<config>
  <listaDrones>
    <dron>DronDelAux</dron>
    <dron>DronVolador</dron>
  </listaDrones>

  <listaSistemasDrones>
    <sistemaDrones nombre="SAWX">
      <alturaMaxima>10</alturaMaxima>
      <cantidadDrones>2</cantidadDrones>
      <contenido>
        <dron>DronDelAux</dron>
        <alturas>
          <altura valor="1">A</altura>
          <altura valor="2">B</altura>
        </alturas>
        <dron>DronVolador</dron>
        <alturas>
          <altura valor="1">C</altura>
        </alturas>
      </contenido>
    </sistemaDrones>
  </listaSistemasDrones>

  <listaMensajes>
    <Mensaje nombre="ApodoDelAux">
      <sistemaDrones>SAWX</sistemaDrones>
      <instrucciones>
        <instruccion dron="DronDelAux">1</instruccion>
        <instruccion dron="DronVolador">1</instruccion>
      </instrucciones>
    </Mensaje>
  </listaMensajes>
</config>
```

Puntos a tener en cuenta:

- Cada `<dron>` dentro de `<contenido>` debe ir seguido inmediatamente de su elemento `<alturas>`.
- La etiqueta de cada mensaje es `<Mensaje>` (con **M** mayúscula).
- El texto de un mensaje se obtiene recorriendo sus instrucciones y tomando la letra que el dron indicado tiene asignada en la altura objetivo.

## Formato del XML de salida

```xml
<respuesta>
  <listaMensajes>
    <mensaje nombre="ApodoDelAux">
      <sistemaDrones>SAWX</sistemaDrones>
      <tiempoOptimo>17</tiempoOptimo>
      <mensajeRecibido>COBRAKAI</mensajeRecibido>
      <instrucciones>
        <tiempo valor="1">
          <acciones>
            <dron nombre="DronDelAux">Subir</dron>
            <dron nombre="DronVolador">Subir</dron>
          </acciones>
        </tiempo>
        <!-- ... un nodo <tiempo> por cada segundo ... -->
      </instrucciones>
    </mensaje>
  </listaMensajes>
</respuesta>
```

En el repositorio se incluye `salida.xml` como ejemplo de un resultado generado.

## Cómo se calcula el tiempo óptimo

El simulador (`Models/SimuladorVuelo.cs`) procesa las instrucciones en orden y lleva el estado de cada dron (altura actual y segundo en el que queda disponible). Para cada instrucción:

```
tiempoLlegada = tiempoDisponible(dron) + |alturaObjetivo − alturaActual(dron)|
tiempoEmision = max(tiempoLlegada, tiempoUltimaEmision) + 1
```

- Un dron se mueve 1 metro por segundo (`Subir` / `Bajar`) y luego emite luz en un segundo.
- **Solo un dron puede emitir luz por segundo**, por eso la emisión no puede ocurrir antes de la última emisión del mensaje.
- Los drones que no hacen nada en un segundo quedan en `Esperar`.
- El **tiempo óptimo** es el segundo en el que ocurre la última emisión de luz.

## Estructura del proyecto

```
IPC2_Proyecto2_202307764/
├── Controllers/
│   └── HomeController.cs        # Todas las acciones de la aplicación
├── Models/
│   ├── ProcesadorXML.cs         # Lectura del XML de entrada
│   ├── SimuladorVuelo.cs        # Tiempo óptimo y línea de tiempo de la simulación
│   ├── SegundoSimulado.cs       # ListaSegundos + generación de DOT de instrucciones
│   ├── ListaSistemas.cs         # Lista de sistemas + generación de DOT de sistemas
│   ├── ListaDrones.cs           # Lista ordenada de drones (nombres únicos)
│   ├── ListaMensajes.cs         # Lista ordenada de mensajes
│   ├── ListaAlturas.cs, ListaDronesSistema.cs, ListaInstrucciones.cs
│   ├── Dron.cs, DronEnSistema.cs, SistemaDrones.cs, Mensaje.cs, Instruccion.cs
│   ├── AlturaLetra.cs, AccionDron.cs
│   ├── Nodo*.cs                 # Nodos de las listas enlazadas
│   └── DatosGlobales.cs         # Instancia global del sistema en memoria
├── Views/
│   ├── Home/                    # Index, CargarArchivo, ListadoDrones, ListadoMensajes,
│   │                            # VerInstrucciones, GraficaSistemas, GraficaInstrucciones, Ayuda
│   └── Shared/                  # Layout y vistas compartidas
├── wwwroot/                     # CSS, JS y Bootstrap
├── Program.cs
├── Proyecto2.csproj
├── Proyecto2.sln
├── salida.xml                   # Ejemplo de salida
└── EnsayoProyecto2.pdf          # Ensayo técnico del proyecto
```

## Rutas principales

| Ruta | Acción |
|---|---|
| `GET /` | Panel de control |
| `GET/POST /Home/CargarArchivo` | Formulario y procesamiento del XML |
| `GET /Home/Inicializar` | Reinicia el sistema |
| `GET /Home/ListadoDrones` · `POST /Home/AgregarDron` | Listado y alta de drones |
| `GET /Home/GraficaSistemas` | Gráfica de sistemas |
| `GET /Home/ListadoMensajes` | Listado de mensajes |
| `GET /Home/VerInstrucciones?nombreMensaje=…` | Simulación de un mensaje |
| `GET /Home/GraficaInstrucciones?nombreMensaje=…` | Gráfica de la simulación |
| `GET /Home/SimularModoInverso?nombreMensaje=…` | Simulación del mensaje invertido |
| `GET /Home/DescargarXML` | Descarga `salida.xml` |
| `GET /Home/Ayuda` | Información del desarrollador |

## Documentación adicional

El archivo [`EnsayoProyecto2.pdf`](EnsayoProyecto2.pdf) contiene el ensayo técnico del sistema: contexto, uso de estructuras de datos dinámicas y conclusiones.

## Autor

**Julio Eduardo Gustavo Alvarado Ramirez** — Carnet 202307764
Universidad de San Carlos de Guatemala
