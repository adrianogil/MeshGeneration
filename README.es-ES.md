# MeshGeneration

[English](README.md) | Español

MeshGeneration es un entorno de experimentación en Unity para aprender y probar
la construcción, edición y procesamiento de mallas procedurales, además del
renderizado mediante shaders. El repositorio reúne prototipos pequeños basados
en escenas; no pretende ser un juego terminado ni un paquete de Unity listo para
producción.

## Contenido

- Utilidades reutilizables para crear vértices y triángulos, transformar
  geometría y combinar mallas.
- Primitivas procedurales como cuadriláteros, círculos, cubos, ortoedros,
  cilindros, conos, esferas, planos curvos y túneles.
- Experimentos de generación de objetos, entre ellos castillos, cofres,
  calabazas y cuerdas.
- Prototipos de edición y procesamiento para extrusión, subdivisión, unión de
  mallas y dos estrategias experimentales de simplificación.
- Experimentos de shaders para el Built-in Render Pipeline, con ejemplos de
  surface shaders, vertex shaders, geometry shaders, burbujas, superficies
  curvas y ray marching.
- Un experimento independiente de renderizado de ojos en
  `Assets/Experiments/01_Eyes`.

## Requisitos

- Unity **2020.3.15f2**. La revisión exacta del editor se encuentra en
  `ProjectSettings/ProjectVersion.txt`.

El proyecto utiliza el Built-in Render Pipeline de Unity y los paquetes
declarados en `Packages/manifest.json`. Abrirlo con otra versión de Unity puede
iniciar una actualización y modificar archivos serializados del proyecto.

## Primeros pasos

1. Clona este repositorio.
2. Añade la carpeta del repositorio como proyecto existente en Unity Hub.
3. Ábrelo con Unity 2020.3.15f2 y espera a que Package Manager resuelva las
   dependencias.
4. Abre una de las escenas de ejemplo indicadas a continuación.
5. En los componentes que tengan inspectores personalizados, utiliza acciones
   como **Generate** o **Simplify** para ejecutar el experimento.

La mayoría de los ejemplos deben abrirse directamente desde la ventana Project.
La lista de escenas de Build Settings no funciona como catálogo de todos los
experimentos.

## Escenas recomendadas

| Área | Escenas |
| --- | --- |
| Sólidos básicos | `Assets/Scenes/SolidsGeneration/CubeGeneration.unity`, `Assets/Scenes/SolidsGeneration/RectCuboidGeneration.unity` |
| Objetos procedurales | `Assets/Scenes/ObjectsGeneration/ProceduralCastle.unity`, `Assets/Scenes/ObjectsGeneration/Chest.unity`, `Assets/Scenes/ObjectsGeneration/Pumpkin.unity` |
| Herramientas de malla | `Assets/Scenes/MeshEditor.unity`, `Assets/Scenes/MeshSimplification.unity`, `Assets/Scenes/SVR19Prototype/MeshExtrusion.unity` |
| Otros generadores | `Assets/Scenes/CubeSphere.unity`, `Assets/Scenes/PCGRope.unity` |
| Shaders | `Assets/Scenes/ShaderExperiments/Circle.unity`, `Assets/Scenes/ShaderExperiments/RayMarching.unity`, `Assets/Scenes/Bubble.unity`, `Assets/Scenes/CircularDot.unity` |
| Experimento independiente | `Assets/Experiments/01_Eyes/Scene/01_Eyes.unity` |

## Estructura del repositorio

- `Assets/Scripts` — Constructores de mallas, generadores, herramientas del
  editor y experimentos de procesamiento.
- `Assets/Scripts/MeshSimplification` — Prototipos de simplificación aleatoria y
  basada en la distancia de los vértices.
- `Assets/Scenes` — Escenas de ejemplo, agrupadas por experimento cuando
  corresponde.
- `Assets/Experiments` — Experimentos autocontenidos con sus propias escenas y
  recursos.
- `Assets/Shaders` — Shaders de ShaderLab y archivos `.cginc` compartidos.
- `Assets/Material`, `Assets/Materials` y `Assets/Textures` — Materiales y
  texturas utilizados en los ejemplos.
- `Packages` — Declaraciones de dependencias de Unity Package Manager.
- `ProjectSettings` — Configuración del proyecto y del editor de Unity.

## Estado del proyecto

Este es un repositorio experimental y orientado al aprendizaje. Las API, escenas
y recursos pueden cambiar sin garantías de compatibilidad, y los ejemplos no
han sido preparados ni validados para utilizarse en producción.

## Contribuciones

Antes de proponer un cambio, consulta [CONTRIBUTING.md](CONTRIBUTING.md), incluida
la política sobre contribuciones automatizadas o asistidas por IA.
