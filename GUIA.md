# Quest Analytics v3 — nombres de jugadores

## Orden de actualización
1. Abre https://supabase.com/dashboard/project/evliotarwhformzzqsay y entra en SQL Editor > New query.
2. Copia migration-v3.sql completo (también entregado por separado como migration-quest-v3.sql). Presiona Run. Debe finalizar sin errores. La migración supone que ya instalaste schema.sql de la v2; si no tienes las tablas, completa esa instalación primero. No borra ni reinicia estadísticas.
3. En el repositorio del panel que ya tenías publicado, reemplaza solo app.js e index.html por los de dashboard/. Mantén style.css y .nojekyll existentes. No subas el archivo SQL al sitio web ni lo ejecutes en GitHub.
4. Aplica los ZIP GeoQuest v10 y AeroQuest v7 sobre v9 y v6 respectivamente, en sus repositorios. Conserva todos los recursos. No cambies URL ni clave pública.
5. Si usas en cambio el panel anterior publicado fuera de GitHub, estos archivos no cambian ese sitio automáticamente: publica la versión nueva en GitHub Pages o actualiza el alojamiento actual. Entra a la URL del panel actualizado e inicia sesión con tu administrador ya autorizado.
6. Juega con una casilla marcada, introduce un apodo, contesta y vuelve al menú. En Jugadores, selecciona aplicación y periodo, busca nombre/apodo o ID y prueba con nombre / sin nombre. Exportar página CSV incluye nombre, ID y todos los resultados visibles (hasta 100 registros por página). Los apodos se muestran como texto y la exportación neutraliza fórmulas de celdas.

## Base de datos y privacidad
La migración añade una columna nullable player_name, adapta la escritura compatible con versiones antiguas y añade un RPC v3 de lectura solo para administradores autorizados. Las funciones v2 y los registros existentes permanecen. En el periodo consultado se muestra el último nombre disponible del perfil; sesiones históricas sin nombre mantienen NULL. Los indicadores agregados no cambian. Dos personas con apodos iguales pueden tener distintos IDs. No hay identificación verificada.
 
Los nombres son información personal; no compartas tu CSV ni el acceso del administrador sin autorización. Revisa requisitos de consentimiento, menores, retención y solicitudes de eliminación antes de publicar. Si corresponde consentimiento explícito, configura requireOptIn: true en quest-config.js de cada juego. Los datos ya enviados no se eliminan automáticamente al desmarcar.

## Validación
Se verificó la lógica de los juegos y del panel con simulaciones, sintaxis JavaScript, caché y archivos. El SQL fue revisado sobre el esquema v2, pero no ejecutado en PostgreSQL real ni en el proyecto Supabase. No se hicieron cambios remotos. Valida en SQL Editor y luego prueba con una partida real.
