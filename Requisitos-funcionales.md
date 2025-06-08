# Requisitos funcionales

Con el fin de diseñar de la mejor forma, se han definido los siguientes requisitos funcionales, los cuales definen en gran medida que es lo que debe hacer el sistema. Se han dividido en las siguientes categorías:

* **Información:** Detallan la información que se almacena o se debe mostar

* **Acción:** Describen las acciones que el usuario puede ejecutar

* **Sincronización:** Garantizan que lo datos estén actualizados y sincronizados

* **Notificación:** Definen alertas y mensajes del sistema

* **Funcionalidad interna:** Definen verificaciones que debe realizar el sistema ante alguna operación

# Módulo de ususarios

| **Código de requisito** | **Tipo de funcionalidad** | **Funcionalidad**        | **Descripción**                                                                                          |
|-------------------------|---------------------------|--------------------------|----------------------------------------------------------------------------------------------------------|
| **RF-INF-01**           | **Información**           | Visualización del perfil | Ver los detalles del emprendimiento                                                                      |
| **RF-INF-02**           | **Información**           | Panel de administración  | Mostrar métricas y listado de cuentas                                                                    |
| **RF-ACC-01**           | **Acción**                | Registro de usuario      | Permitir el registro de usuarios y emprendedores, mediante la creación de cuenta con correo y contraseña |
| **RF-ACC-02**           | **Acción**                | Inicio de sesión         | Autenticar al usuario mediante el correo y la contraseña                                                 |
| **RF-ACC-03**           | **Acción**                | Gestión de cuentas       | Modificar, editar o eliminar la cuenta del usuario                                                       |
| **RF-FI-01**            | **Funcionalidad interna** | Validación de JWT        | Verificar token JWT para autenticación                                                                   |
| **RF-SIN-01**           | **Sincronización**        | Replicación de roles     | Sincronización de roles y permisos en todos los módulos                                                  |
| **RF-NOT-01**           | **Notificación**          | Confirmar el registro    | Envío de correo electrónico de bienvenida tras el registro                                               |

# Módulo de emprendimientos

| **Código de requisito** | **Tipo de funcionalidad** | **Funcionalidad**                        | **Descripción**                                                                                 |
|-------------------------|---------------------------|------------------------------------------|-------------------------------------------------------------------------------------------------|
| **RF-INF-01**           | **Información**           | Detalles del emprendimiento              | Ver los detalles del emprendimiento                                                             |
| **RF-INF-02**           | **Información**           | Catalogo de emprendimeintos              | Listar cada uno de los emprendimientos creados, tener filtros como sector, tags o servicios     |
| **RF-ACC-01**           | **Acción**                | Registar emprendimiento                  | Ingresar todos los detalles de un emprendimiento, permitir guardarlo como borrador o publicarlo |
| **RF-ACC-02**           | **Acción**                | Editar/Eliminar                          | Modificar los detalles del emprendimiento o  eliminarlos según sea el caso                      |
| **RF-SIN-01**           | **Sincronización**        | Actualizar la búsqueda                   | Actualizar los emprendimientos agregados para una indexación inmediata                          |
| **RF-NOT-01**           | **Notificación**          | Confirmar el registro del emprendimiento | Notificar al emprendedor de la publicación exitosa del emprendimiento                           |

# Módulo de eventos

| **Código de requisito** | **Tipo de funcionalidad** | **Funcionalidad**           | **Descripción**                                                               |
|-------------------------|---------------------------|-----------------------------|-------------------------------------------------------------------------------|
| **RF-INF-01**           | **Información**           | Detalles del evento         | Ver los detalles del evento                                                   |
| **RF-INF-02**           | **Información**           | Panel de eventos            | Listar los eventos creados por el organizador, con filtros                    |
| **RF-INF-03**           | **Información**           | Estadísticas de eventos     | Mostrar métricas                                                              |
| **RF-ACC-01**           | **Acción**                | Crear evento                | Ingresar detalles del evento y guardarlo como borrador                        |
| **RF-ACC-02**           | **Acción**                | Publicar evento             | Cambiar el estado del evento publicado                                        |
| **RF-ACC-03**           | **Acción**                | Editar/Eliminar             | Modificar o eliminar eventos                                                  |
| **RF-SIN-01**           | **Sincronización**        | Notificación a inscritos    | Envío de actualizaciones a asistentes en caso de cambio en un evento          |
| **RF-SIN-02**           | **Sincronización**        | Actualización de búsqueda   | Sincronizar eventos publicados para la indexación inmediata                   |
| **RF-NOT-01**           | **Notificación**          | Confirmación de publicación | Notificar al organizador por correo cuando un evento se publica exitosamente. |

# Módulo de novedades

| **Código de requisito** | **Tipo de funcionalidad** | **Funcionalidad**           | **Descripción**                                                               |
|-------------------------|---------------------------|-----------------------------|-------------------------------------------------------------------------------|
| **RF-INF-01**           | **Información**           | Información de la novedad         | Ver la información contenida en la novedad                                                   |
| **RF-INF-02**           | **Información**           | Panel de novedades            | Listar las novedades creadas por el autor                    |
| **RF-INF-03**           | **Información**           | Comentarios     | Ver comentarios realizados en la novedad                                                              |
| **RF-ACC-01**           | **Acción**                | Crear novedad                | Ingresar detalles de la novedad y guardarlo como borrador                        |
| **RF-ACC-02**           | **Acción**                | Publicar novedad             | Cambiar el estado de la novedad                                        |
| **RF-ACC-03**           | **Acción**                | Editar/Eliminar novedad             | Modificar o eliminar novedades                                                  |
| **RF-ACC-04**           | **Acción**                | Publicar comentario             | Publicar un comentario en la novedad                                                  |
| **RF-ACC-05**           | **Acción**                | Editar/Eliminar comentario            | Modificar o eliminar comentarios                                                  |
| **RF-SIN-01**           | **Sincronización**        | Actualización de búsqueda   | Sincronizar novedades publicadas para la indexación inmediata                   |
| **RF-NOT-01**           | **Notificación**          | Confirmación de publicación | Notificar al autor por correo cuando una novedad se publica exitosamente. |
| **RF-NOT-02**           | **Notificación**          | Notificación de comentario nuevo | Notificar al autor cuando un usuario ha realizado un comentario |