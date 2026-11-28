# Directorios por dominio (`x:Domain.directoryId`)

Fase 9. Sustituye la función de la edición Enterprise «Per-domain directories» **desde cero**. Escrita solo a partir de
fuentes permitidas (ver `../README.md`, «Reglas de la sala limpia»).

## 1. Fuentes

- Documentación pública, «Directories › Overview › Per-domain directories»
  (<https://stalw.art/docs/auth/directories/overview/>) y «Directories › OpenID Connect»
  (<https://stalw.art/docs/auth/directories/oidc/>).
- El esquema `resources/schema/schema.json.gz`: `x:Domain.directoryId` (`objectId` → `x:Directory`) y
  `x:Authentication.directoryId`.
- El código AGPL de esta rama. Las marcas `// [fragmento SEL eliminado: N líneas]` solo dicen **dónde** engancharse;
  no se intenta adivinar lo que había.

## 2. Qué dice la documentación (resumen verificable)

1. Un dominio puede usar un directorio distinto del predeterminado poniendo su propio `directoryId`, que **tiene
   prioridad** sobre `Authentication.directoryId`. Un servidor puede servir un dominio desde un directorio externo,
   otro desde un proveedor de identidad y un tercero desde el directorio interno.
2. Las contraseñas se enrutan por el **dominio del nombre de usuario**.
3. Los tokens de portador sin nombre de usuario se enrutan por sus *claims*, leídos antes de validarlos:
   - un token cuyo `iss` coincide con el emisor de **exactamente un** directorio OpenID Connect va a ese directorio;
   - si no, se toma el dominio de la primera dirección entre `email`, `preferred_username` y `upn`, y se usa el
     directorio de ese dominio;
   - sin dominio, va al directorio predeterminado.
4. Tras validar un token de un directorio OIDC externo, el dominio de la cuenta debe estar servido por **ese mismo**
   directorio (si no, el inicio de sesión falla: «The account's domain is not served by the directory that
   authenticated it»). Evita que los tokens de un proveedor inicien sesión en cuentas de otro.
5. Sin `directoryId` en el dominio y sin directorio predeterminado, el dominio usa las cuentas internas (contraseñas
   propias de Stalwart).

## 3. Diseño

Todo va tras la feature `bezenti`. Ya existen: el mapa de directorios por id (`storage.directories`), el predeterminado
(`storage.directory`), el campo `Domain.directory_id` del registro y las comprobaciones del punto 4 de arriba
(`assert_account_directory`, que compara por **puntero** `Arc::ptr_eq`: las funciones nuevas deben devolver el `Arc` del
mapa, no una copia). Falta:

| Pieza | Cambio |
|---|---|
| `DomainCache` | campo `directory_id: Option<u32>` (rellenado al construir la caché desde el registro) |
| `get_directory_for_cached_domain` | `directory_id` del dominio, si existe en el mapa; si no, el predeterminado |
| `get_directory_for_domain(nombre)` | resuelve el dominio por nombre (caché) y delega en la anterior; dominio desconocido → predeterminado |
| `get_directory_for_issuer(iss)` | el directorio OIDC que acepta ese emisor **si es exactamente uno**; si hay cero o varios → `None` (sigue el enrutado por dominio) |
| `get_directory_for_host` | sin cambios (siempre el predeterminado): los directorios por servidor virtual no forman parte de esta fase |

### Decisiones

- **Id colgante.** Si `directoryId` apunta a un id que no está en el mapa (objeto borrado y configuración aún sin
  recargar), se usa el predeterminado. Un directorio que existe pero no pudo cargarse sí está en el mapa como
  `Unavailable` y falla de forma explícita en el inicio de sesión: nunca cae al predeterminado.
- **Emisor ambiguo.** Dos directorios OIDC con el mismo emisor no se desempatan: se enruta por dominio.
- **Recarga.** Como el resto de directorios, un cambio exige recargar la configuración (en la práctica, reiniciar).

## 4. Fuera de esta fase

Directorios de un inquilino con cuota `maxDirectories`; directorios por servidor virtual (`get_directory_for_host`);
SCIM como autoridad por dominio distinta de la existente (fase 7).

## 5. Pruebas

- La CI compila con la feature `bezenti` y pasa las pruebas existentes (nada cambia sin `directoryId` en ningún dominio).
- Comprobación de integración en el despliegue real (no automatizable sin un proveedor OIDC falso con firma RS256, que
  la imagen de CI no incluye): `bezenti.com` con `directoryId` = Keycloak y un dominio de cliente sin él, sin directorio
  predeterminado: (a) un token de Keycloak inicia sesión en `bezenti.com`; (b) la contraseña de una cuenta del dominio
  del cliente inicia sesión; (c) esa misma contraseña en una cuenta de `bezenti.com` **no**; (d) el token de Keycloak
  no inicia sesión en una cuenta del dominio del cliente (comprobación del punto 4).
