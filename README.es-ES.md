# 3D-frontend  

Una [Claude Code](https://docs.anthropic.com/en/docs/claude-code) habilidad que enseña a Claude cómo construir sitios web 3D inmersivos controlados por desplazamiento — HTML de un solo archivo, sin necesidad de herramientas de construcción.  

Cuando esta habilidad está instalada, pedirle a Claude Code que cree una "página de aterrizaje 3D", "experiencia 3D controlada por desplazamiento" o "recorrido por una habitación" producirá un archivo `.html` autocontenido con una escena Three.js WebGL controlada por la posición de desplazamiento, con contenido HTML superpuesto al mundo 3D.  

## Inicio Rápido  

Instale esta habilidad en su proyecto de Claude Code:  

```bash  
claude install-skill https://github.com/liuzy/3d-frontend  
```  

Luego solo pregunte:  

```
> Hazme una página de aterrizaje 3D para una marca de café con un efecto de vuelo  
```  

## Qué Contiene  

```
3D-frontend.md            # Definición de la habilidad — las instrucciones que Claude sigue  
references/PATTERNS.md     # Más de 40 patrones de código listos para copiar y pegar (1800 líneas)  
demo/                      # Páginas de ejemplo construidas con esta habilidad  
```  

**`3D-frontend.md`** — Cubre arquitectura de escenas, animación de cámaras, enlace de desplazamiento, superposición de contenido, recorridos por habitaciones, pulido visual, anti-patrones y dirección estética.  

**`PATTERNS.md`** — Patrones listos para producción: trayectorias de cámara spline, iluminación de tres puntos, brillo falso (fake bloom), texturas procedurales (mármol, madera), cielos degradados, sombreadores de agua, resplandor Fresnel, transiciones de niebla, InstancedMesh, partículas y más. Todos compatibles con Three.js r128.  

## Tecnologías  

| Biblioteca | Versión | Rol |  
|------------|---------|-----|  
| [Three.js](https://threejs.org/) | r128 | Renderizado 3D WebGL |  
| [GSAP](https://gsap.com/) | 3.12.5 | Motor de animación |  
| [ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) | 3.12.5 | Vinculación de desplazamiento a animación |  

Todo se carga a través de CDN. Los resultados son archivos únicos `.html` — sin npm, sin empaquetador, sin framework.  

## Páginas de Demostración  

La carpeta `demo/` contiene páginas de ejemplo que muestran diferentes tipos de experiencias. Abra cualquier archivo directamente en un navegador.  

## Tipos de Experiencias  

La habilidad admite varios tipos de experiencias 3D controladas por desplazamiento:  

| Tipo | Comportamiento de la Cámara |  
|------|----------------|  
| Room Walk-through | Moverse a través de espacios interiores conectados |  
| Tunnel / Corridor | Volar hacia adelante a lo largo de un camino |  
| Landscape Flyover | Barrido sobre el terreno |  
| Orbit / Showcase | Rotar alrededor de un objeto central |  
| Vertical Descent | Caída a través de capas |  
| Spline Path | Seguir una trayectoria 3D curva |  

## Licencia  

MIT
