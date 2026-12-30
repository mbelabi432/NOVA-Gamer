# NOVA Gamer — investigación y plan de mejora

## Referencias estudiadas
- Bazzite integra Steam, Proton, Lutris, controladores, herramientas de monitorización y opciones de recuperación; también separa escritorio de modo consola y avisa de limitaciones de hardware.
- Fedora/Bazzite muestran que controladores, códecs y launchers requieren atención específica según GPU.
- Debian Live permite crear una imagen de juegos separada de las ediciones generales.

## Objetivo de NOVA Gamer
Una edición de escritorio para jugar y usar el PC a diario. Debe medir y explicar el rendimiento, no prometer aumentos de FPS universales.

## Contenido recomendado
- Steam y Proton; Heroic o Lutris como opciones para bibliotecas externas, siempre comprobando sus requisitos.
- MangoHud para monitorización en juegos y Gamescope cuando la GPU lo soporte.
- Vulkan tools, Mesa y firmware adecuados a la GPU; controladores NVIDIA solo mediante el método soportado por la base Debian.
- Panel NOVA Gamer: CPU, GPU, RAM, temperaturas disponibles, uso, espacio y estado del controlador.
- Perfiles conservadores y reversibles: equilibrado, ahorro y juego; registrar cambios y permitir restaurar.
- Verificador de compatibilidad que consulte datos conocidos de Proton/anti-cheat y muestre fecha y fuente. No afirmar que todos los juegos multijugador funcionan.
- Herramientas de mandos, audio, captura y streaming como componentes opcionales.
- Modo Big Picture de Steam como opción; modo consola separado solo tras validar hardware y sesión gráfica.

## Límites de diseño
No desactivar mitigaciones de seguridad, servicios esenciales ni procesos del sistema para ganar FPS. No aplicar overclock automático. Los requisitos de GPU, RAM y espacio deben mostrarse antes de instalar.

## Próximos hitos
1. Definir variantes por GPU y escritorio.
2. Preparar Steam/Proton y controladores con licencias y repositorios correctos.
3. Implementar panel de hardware y perfiles reversibles.
4. Crear pruebas comparables con FPS, frametimes y consumo, publicando hardware exacto.
5. Probar anticheat, mandos, suspensión, actualizaciones y recuperación.

## Criterios de aceptación
Arranque e instalación verificados; Steam abre; un juego nativo y uno compatible con Proton probados; GPU identificada correctamente; perfil de rendimiento se puede revertir; resultados medidos y no inventados.
