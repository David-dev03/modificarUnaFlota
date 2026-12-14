# Práctica: ¿quién puede modificar una flota? (`bshipAlong`)

**Alumno:** David Muñoz Valdés  
**Módulo:** Desarrollo Web en Entorno Servidor (2º DAW)  
**Repositorio de entrega:** https://github.com/David-dev03/modificarUnaFlota.git

---

## 0. Preparación y verificación del corte

Se ha clonado `https://github.com/IES-Rafael-Alberti/bshipAlong.git` en una instancia local aislada, comprobando el commit exacto pedido en el enunciado:

```text
$ git checkout cf09a6f
HEAD is now at cf09a6f Expect eleven migrations in PostgreSQL verification

$ git rev-parse HEAD
cf09a6ff793e7bd305c7beef15ae0656dd22eff1
```

La aplicación se ha arrancado en local sobre OpenJDK `25.0.2` con H2 en memoria, generando una clave efímera para la sesión con `openssl rand -base64 32` en `APP_SECURITY_JWT_SECRET` y ejecutando `./mvnw spring-boot:run` sin modificar ninguna clase de seguridad. En este informe se han omitido contraseñas, claves, cabeceras `Authorization` y tokens JWT.

---

## 1. Preparación de la partida

1. **Registro y login de dos cuentas locales distintas:**  
   - `POST /auth/register` para `jugador1` → `HTTP 201` (`{"username": "jugador1"}`).  
   - `POST /auth/register` para `jugador2` → `HTTP 201` (`{"username": "jugador2"}`).  
   - `POST /auth/login` con cada cuenta → `HTTP 200` (obteniendo cada uno su `accessToken` con rol `PLAYER`).

2. **Creación, unión y colocación de barcos:**  
   - `jugador1` crea la partida con `POST /api/games` y cuerpo `{"boardSize": 10}` → `HTTP 201` (`Location: /api/games/1`). Se le asigna el tablero `ownBoardId: 1` (`creatorBoardId: 1`).  
   - `jugador2` se une con `POST /api/games/1/join` → `HTTP 200`. Recibe su propio tablero `ownBoardId: 2`.  
   - `jugador1` coloca su barco con `POST /api/games/1/ships` (`{"shipName":"Patrulla","length":2,"startX":0,"startY":0,"isHorizontal":true}`) → `HTTP 201`, creando el barco `id: 1` en el tablero `1`.  
   - `jugador2` coloca su barco con `POST /api/games/1/ships` (`{"shipName":"Corbeta","length":2,"startX":4,"startY":4,"isHorizontal":true}`) → `HTTP 201`, creando el barco `id: 2` en el tablero `2`.

3. **Estado inicial del barco `id: 1` leído por su propietario (`jugador1`) antes de confirmar flotas:**

```json
// GET /api/games/1 (autenticado como jugador1) -> HTTP 200
{
  "id": 1,
  "boardSize": 10,
  "status": "PENDING",
  "createdAt": "2026-12-14T12:45:11.935359",
  "ships": [
    {
      "id": 1,
      "shipName": "Patrulla",
      "length": 2,
      "startX": 0,
      "startY": 0,
      "isHorizontal": true,
      "sunk": false
    }
  ],
  "attacks": [],
  "creatorBoardId": 1,
  "turnBoardId": null,
  "winnerBoardId": null,
  "ownBoardId": 1
}
```

---

## 2. Contraste de propiedad (flota sin confirmar, `status: PENDING`)

Manteniendo ambas flotas sin confirmar para no mezclar permisos de propiedad con bloqueo por estado, se ejecutaron los controles positivos (con `jugador1`, dueño del barco `id: 1`) y negativos (con `jugador2`, rival en la misma partida):

### Tabla de controles realizados

| Control | Actor | Operación y cuerpo enviado | Estado HTTP | Estado real del barco `id: 1` leído por `jugador1` tras la petición |
|---|---|---|---|---|
| **Estado base** | `jugador1` (dueño) | Lectura inicial `GET /api/games/1` | `200` | `Patrulla`, `length: 2`, `(0,0)`, `isHorizontal: true` |
| **Positivo (`PUT`)** | `jugador1` (dueño) | `PUT /api/games/1/ships/1` → `{"shipName":"Fragata","length":3,"startX":1,"startY":2,"isHorizontal":false}` | `200` | Cambia a `Fragata`, `length: 3`, `(1,2)`, `isHorizontal: false` |
| **Positivo (`PATCH`)** | `jugador1` (dueño) | `PATCH /api/games/1/ships/1` → `{"shipName":"Destructor","startY":5}` | `200` | Cambia a `Destructor`, `length: 3`, `(1,5)`, `isHorizontal: false` |
| **Negativo (`PUT`)** | `jugador2` (rival) | `PUT /api/games/1/ships/1` → `{"shipName":"Sabotaje","length":2,"startX":0,"startY":0,"isHorizontal":true}` | `403` | **Sin cambios:** sigue `Destructor`, `length: 3`, `(1,5)`, `isHorizontal: false` |
| **Negativo (`PATCH`)** | `jugador2` (rival) | `PATCH /api/games/1/ships/1` → `{"startX":7}` | `403` | **Sin cambios:** sigue `Destructor`, `length: 3`, `(1,5)`, `isHorizontal: false` |

### Evidencias comparables del antes y después

**1. Tras los cambios válidos del propietario (`PUT` y luego `PATCH` de `jugador1`):**

```json
// tras PUT /api/games/1/ships/1 por jugador1 -> HTTP 200 (y verificado con GET /api/games/1)
"ships": [
  {
    "id": 1,
    "shipName": "Fragata",
    "length": 3,
    "startX": 1,
    "startY": 2,
    "isHorizontal": false,
    "sunk": false
  }
]

// tras PATCH /api/games/1/ships/1 {"shipName":"Destructor","startY":5} por jugador1 -> HTTP 200
"ships": [
  {
    "id": 1,
    "shipName": "Destructor",
    "length": 3,
    "startX": 1,
    "startY": 5,
    "isHorizontal": false,
    "sunk": false
  }
]
```

**2. Intentos del rival (`jugador2`) sobre el barco `id: 1` y comprobación posterior con `jugador1`:**

```json
// PUT /api/games/1/ships/1 (autenticado como jugador2) -> HTTP 403
{
  "error": "FORBIDDEN",
  "message": "Only the board owner can edit this ship",
  "timestamp": "2026-12-14T11:45:12.007860Z"
}

// PATCH /api/games/1/ships/1 (autenticado como jugador2) -> HTTP 403
{
  "error": "FORBIDDEN",
  "message": "Only the board owner can edit this ship",
  "timestamp": "2026-12-14T11:45:12.014423Z"
}

// GET /api/games/1 (autenticado como jugador1, dueño real del barco) -> HTTP 200
{
  "id": 1,
  "boardSize": 10,
  "status": "PENDING",
  "createdAt": "2026-12-14T12:45:11.935359",
  "ships": [
    {
      "id": 1,
      "shipName": "Destructor",
      "length": 3,
      "startX": 1,
      "startY": 5,
      "isHorizontal": false,
      "sunk": false
    }
  ],
  "attacks": [],
  "creatorBoardId": 1,
  "turnBoardId": null,
  "winnerBoardId": null,
  "ownBoardId": 1
}
```

Al comparar los cinco campos editables (`shipName: "Destructor"`, `length: 3`, `startX: 1`, `startY: 5`, `isHorizontal: false`) antes y después de los dos intentos de `jugador2`, se comprueba con la lectura del propietario que ninguno se alteró. Si hubiéramos consultado `GET /api/games/1` con el token de `jugador2`, solo habríamos visto su propio barco (`Corbeta`, `id: 2`) porque la API oculta siempre la flota rival, de modo que no ver el barco `1` desde `jugador2` nunca serviría como prueba de integridad.

---

## 3. Recorrido completo de la partida hasta la victoria y comparativa de vistas

### Confirmación de flotas y bloqueo por estado

1. `jugador1` confirma su flota: `POST /api/games/1/ready` → `HTTP 200` (`status: "PENDING"`, `turnBoardId: null`, porque falta el rival).
2. **Separación entre propiedad y regla de estado:** justo después de confirmar, el propio dueño `jugador1` intenta `PATCH /api/games/1/ships/1` (`{"startX": 2}`) y recibe **`HTTP 409`**:
   ```json
   {
     "error": "CONFLICT",
     "message": "Confirmed fleet cannot be changed",
     "timestamp": "2026-12-14T11:45:12.035183Z"
   }
   ```
3. `jugador2` confirma su flota: `POST /api/games/1/ready` → `HTTP 200`. Al estar listos los dos tableros, la partida pasa a `status: "IN_PROGRESS"` y **comienza el creador** (`turnBoardId: 1`, que coincide con `creatorBoardId: 1`).

### Secuencia de turnos y victoria

El barco de `jugador1` (`Destructor`, longitud 3 vertical desde `(1,5)`) ocupa `(1,5)`, `(1,6)` y `(1,7)` en el tablero `1`. El barco de `jugador2` (`Corbeta`, longitud 2 horizontal desde `(4,4)`) ocupa `(4,4)` y `(5,4)` en el tablero `2`.

| Turno | Atacante | Petición | Tablero objetivo (`targetBoardId`) | Resultado | Nuevo `turnBoardId` / Estado |
|---:|---|---|---:|---|---|
| 1 | `jugador1` (tablero `1`) | `POST /api/games/1/attacks` `{"x":4,"y":4}` → `201` | `2` | `hit: true` (tocado) | Pasa a `2` (`IN_PROGRESS`) |
| 2 | `jugador2` (tablero `2`) | `POST /api/games/1/attacks` `{"x":0,"y":0}` → `201` | `1` | `hit: false` (agua, el barco se movió en el apartado 2) | Pasa a `1` (`IN_PROGRESS`) |
| 3 | `jugador1` (tablero `1`) | `POST /api/games/1/attacks` `{"x":5,"y":4}` → `201` | `2` | `hit: true` (hunde `Corbeta`) | `turnBoardId: null`, **`status: "WON"`**, **`winnerBoardId: 1`** |

### Comparativa de `GET /api/games/1` según quién consulta (en curso y al finalizar)

| Solicitante | En `IN_PROGRESS` (tras el turno 1) | En `WON` (al terminar la partida) |
|---|---|---|
| **Sin autenticar** | `HTTP 200`. Ve metadatos (`status: "IN_PROGRESS"`, `creatorBoardId: 1`, `turnBoardId: 2`), pero `ownBoardId: null`, **`ships: []` y `attacks: []`**. | `HTTP 200`. Ve `status: "WON"` y `winnerBoardId: 1`, pero sigue recibiendo **`ships: []` y `attacks: []`**. |
| **`jugador1` (tablero 1)** | `HTTP 200`. `ownBoardId: 1`. En `ships` ve **solo su barco** (`Destructor`, `id: 1`). En `attacks` ve los ataques registrados con su `targetBoardId`. | `HTTP 200`. `ownBoardId: 1`, `winnerBoardId: 1`. En `ships` sigue viendo **únicamente su propio barco** (`Destructor`, `sunk: false`) y los 3 ataques, sin recibir el objeto `Ship` rival aunque ya esté hundido. |
| **`jugador2` (tablero 2)** | `HTTP 200`. `ownBoardId: 2`. En `ships` ve **solo su barco** (`Corbeta`, `id: 2`, `sunk: false`) y la lista de `attacks`. | `HTTP 200`. `ownBoardId: 2`, `winnerBoardId: 1`. En `ships` ve **solo su barco** (`Corbeta`, ahora con `"sunk": true`) y los 3 ataques. |

Extractos reales en estado `WON`:

```json
// GET /api/games/1 SIN AUTENTICAR en estado WON -> HTTP 200
{
  "id": 1,
  "boardSize": 10,
  "status": "WON",
  "createdAt": "2026-12-14T12:45:11.935359",
  "ships": [],
  "attacks": [],
  "creatorBoardId": 1,
  "turnBoardId": null,
  "winnerBoardId": 1,
  "ownBoardId": null
}

// GET /api/games/1 como jugador1 (ganador) en estado WON -> HTTP 200
{
  "id": 1,
  "boardSize": 10,
  "status": "WON",
  "ships": [
    { "id": 1, "shipName": "Destructor", "length": 3, "startX": 1, "startY": 5, "isHorizontal": false, "sunk": false }
  ],
  "attacks": [
    { "id": 1, "x": 4, "y": 4, "hit": true, "targetBoardId": 2 },
    { "id": 2, "x": 0, "y": 0, "hit": false, "targetBoardId": 1 },
    { "id": 3, "x": 5, "y": 4, "hit": true, "targetBoardId": 2 }
  ],
  "creatorBoardId": 1,
  "turnBoardId": null,
  "winnerBoardId": 1,
  "ownBoardId": 1
}

// GET /api/games/1 como jugador2 en estado WON -> HTTP 200
{
  "id": 1,
  "boardSize": 10,
  "status": "WON",
  "ships": [
    { "id": 2, "shipName": "Corbeta", "length": 2, "startX": 4, "startY": 4, "isHorizontal": true, "sunk": true }
  ],
  "attacks": [
    { "id": 1, "x": 4, "y": 4, "hit": true, "targetBoardId": 2 },
    { "id": 2, "x": 0, "y": 0, "hit": false, "targetBoardId": 1 },
    { "id": 3, "x": 5, "y": 4, "hit": true, "targetBoardId": 2 }
  ],
  "creatorBoardId": 1,
  "turnBoardId": null,
  "winnerBoardId": 1,
  "ownBoardId": 2
}
```

---

## 4. Análisis y rastreo en el código (`cf09a6f`)

### 4.1. ¿Dónde se exige autenticación, dónde se exige un rol y por qué estar autenticado no demuestra ser dueño de un barco?

Las reglas por ruta y método HTTP están definidas en `ApiSecurityConfiguration.apiFilterChain` (`src/main/java/es/daw2a/bshipalong/config/ApiSecurityConfiguration.java`, líneas 91-103):

```java
.authorizeHttpRequests(auth -> auth
        .requestMatchers(HttpMethod.POST, "/auth/login", "/auth/register").permitAll()
        .requestMatchers(HttpMethod.GET, "/api/games", "/api/games/**").permitAll()
        .requestMatchers(HttpMethod.GET, "/api/users").hasRole("ADMIN")
        .requestMatchers(HttpMethod.POST, "/api/users").hasRole("ADMIN")
        .requestMatchers(HttpMethod.DELETE, "/api/users/{id}").hasRole("ADMIN")
        .requestMatchers(HttpMethod.DELETE, "/api/games/{id}").hasRole("ADMIN")
        .dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()
        .anyRequest().authenticated())
```

- **Rutas públicas:** `POST /auth/login`, `POST /auth/register` y las lecturas `GET /api/games` y `GET /api/games/**`.
- **Rutas que exigen rol (`ROLE_ADMIN`):** gestión de usuarios (`/api/users/**`) y cancelación de partidas (`DELETE /api/games/{id}`). Los roles del usuario no se fían del payload del JWT, sino que `JwtAuthFilter.doFilterInternal` (`src/main/java/es/daw2a/bshipalong/security/JwtAuthFilter.java`, líneas 59-71) los carga en cada petición desde base de datos (`users.findWithRolesByUsername(username)`) construyendo autoridades `"ROLE_" + role.getName()`.
- **Resto de operaciones (`POST`, `PUT`, `PATCH` sobre `/api/games/**`):** caen en `.anyRequest().authenticated()`.

Tener una cuenta autenticada (e incluso el rol `PLAYER`) solo demuestra **quién hace la petición** y que tiene permiso general para usar endpoints de juego, pero en el filtro HTTP no se sabe a qué jugador pertenece el barco `shipId` de la URL. En nuestra partida tanto `jugador1` como `jugador2` están autenticados con `ROLE_PLAYER`, así que ambos superan `SecurityFilterChain`; saber si `shipId=1` es suyo exige cargar el barco en base de datos y comprobar el propietario de su tablero.

### 4.2. Recorrido de `PUT` y `PATCH`, relación barco-tablero-jugador y caso sin propietario

1. **Entrada en el controlador (`src/main/java/es/daw2a/bshipalong/web/GameController.java`, líneas 89-101):**
   - `PUT /api/games/{id}/ships/{shipId}` entra en `GameController.replaceShip(id, shipId, dto)`, valida `@Valid PlaceShipDTO` y delega en `service.replaceShip(id, shipId, dto)`.
   - `PATCH /api/games/{id}/ships/{shipId}` entra en `GameController.patchShip(id, shipId, patch)`, recibe un `JsonNode` y delega en `service.patchShip(id, shipId, patch)`.

2. **Relación en el modelo de dominio:**
   - `Ship` (`domain/Ship.java`, líneas 23-25) pertenece a un tablero mediante `@ManyToOne @JoinColumn(name = "board_id", nullable = false) private Board board;`.
   - `Board` (`domain/Board.java`, líneas 17-24) pertenece a una `Game` (`game_id`, obligatorio) y se asocia opcionalmente a un jugador mediante `@ManyToOne @JoinColumn(name = "player_id") private AppUser player;`.

3. **Comprobación de propiedad en `GameService` (`service/GameService.java`, líneas 223-252 y 551-557):**  
   Tanto `replaceShip` (línea 228) como `patchShip` (línea 250) bloquean la partida (`findGameForUpdate`), recuperan el barco comprobando que pertenezca a ese `gameId` (`findShip`, líneas 541-548) e invocan `ensureShipOwner(ship)` **antes** de validar reglas de edición o tocar campos:

   ```java
   private void ensureShipOwner(Ship ship) {
       String username = currentUsername();
       AppUser owner = ship.getBoard() == null ? null : ship.getBoard().getPlayer();
       if (username == null || owner == null || !username.equals(owner.getUsername())) {
           throw new AccessDeniedException("Only the board owner can edit this ship");
       }
   }
   ```

   - Si pide editarlo el rival u otro usuario ajeno, `username.equals(owner.getUsername())` es `false` y lanza `AccessDeniedException` (`403 FORBIDDEN`).
   - **Si el tablero no tiene propietario (`owner == null`, tablero heredado pre-V10):** la condición `owner == null` también entra en el `if` y lanza exactamente la misma `AccessDeniedException` (`403`), impidiendo que nadie edite barcos de partidas heredadas sin dueño. Esto queda probado en `ShipUpdateHttpTest.legacyBoardRejectsUpdatesAndJoining` (`src/test/java/es/daw2a/bshipalong/web/ShipUpdateHttpTest.java`, líneas 156-176).

### 4.3. Otras comprobaciones que impiden editar una flota y por qué probar la propiedad antes de confirmar

Superado `ensureShipOwner`, `replaceShip` y `patchShip` ejecutan:
- **`ensureSupportedGame(game)`** (`GameService.java`, líneas 528-533): rechaza con `IllegalStateException` (`409`) partidas anteriores a V11 que tenían jugador pero carecían de `creatorBoardId`.
- **`ensureShipEditable(game, ship.getBoard())`** (`GameService.java`, líneas 559-568), que agrupa tres restricciones de estado del juego:
  1. `ensureFleetEditable(game, board)` (líneas 535-539): si `board.isReady()` es `true` o `game.getStatus() != GameStatus.PENDING`, lanza `IllegalStateException("Confirmed fleet cannot be changed")` (`409`).
  2. Si la partida no está activa o su estado es `WON` o `CANCELLED` (líneas 561-564), lanza `IllegalStateException("Cannot edit ships on a finished or cancelled game")` (`409`).
  3. Si ya existe algún ataque en la partida (`!attackRepository.findByGame_Id(game.getId()).isEmpty()`, líneas 565-567), lanza `IllegalStateException("Cannot edit ships after the first attack")` (`409`, verificado en `ShipUpdateHttpTest.editAfterAttackReturns409ThroughHttp`, líneas 93-112).
- **`validateShipConfiguration(...)`** (líneas 416-454): valida dimensiones, límites del tablero, nombre duplicado dentro del mismo tablero y solapamiento entre barcos (`IllegalArgumentException` → `400`).

El contraste del apartado 2 **debe hacerse antes de confirmar las flotas** porque necesitamos comparar en igualdad de condiciones el control positivo (el dueño sí puede editar) frente al control negativo (el rival no puede). Una vez confirmada la flota con `/ready`, ni siquiera el propio dueño puede editar su barco (como comprobamos con el `409 CONFLICT` tras `ready`), por lo que el control positivo dejaría de funcionar por una regla temporal del juego ajena a la propiedad.

### 4.4. Cómo se decide qué flota aparece en las lecturas, por qué una lista vacía no prueba integridad y excepción de tableros heredados

La proyección de lectura se resuelve en `GameService.toResponse(Game game)` (`GameService.java`, líneas 460-500):

```java
boolean playerGame = boards.stream().anyMatch(board -> board.getPlayer() != null);
Board ownBoard = null;
if (username != null) {
    AppUser player = playerByUsername(username);
    ownBoard = boards.stream()
            .filter(board -> board.getPlayer() != null
                    && board.getPlayer().getId().equals(player.getId()))
            .findFirst()
            .orElse(null);
}
if (playerGame && ownBoard == null) {
    return new GameResponseDTO(game.getId(), game.getBoardSize(), game.getStatus().name(),
            game.getCreatedAt(), List.of(), List.of(), game.getCreatorBoardId(),
            game.getTurnBoardId(), game.getWinnerBoardId(), null);
}
Board viewerBoard = ownBoard;
var ships = shipRepository.findByGame_Id(game.getId()).stream()
        .filter(s -> !playerGame
                || viewerBoard != null && s.getBoard().getId().equals(viewerBoard.getId()))
        .map(this::toShipResponse)
        .toList();
```

- **Por qué `ships: []` (o no ver el barco rival) no demuestra que no hubiera modificación:** si consultamos sin token o con una cuenta ajena (`ownBoard == null`), `toResponse` devuelve siempre `ships: []` por privacidad aunque existan barcos en la base de datos (`GamePrivacyHttpTest.anonymousDetailOfPlayerGameHidesFleetAndAttacks`, líneas 59-71). Y si consultamos con `jugador2`, el `.filter(...)` solo incluye barcos de `ownBoardId = 2`. Por tanto, la única forma válida vía HTTP de demostrar que el barco del `jugador1` no cambió tras el ataque `PUT/PATCH` del rival es leerlo autenticado como `jugador1`.
- **Excepción de los tableros heredados sin dueño (pre-V10):** cuando **ningún** tablero de la partida tiene propietario (`playerGame == false`), no se entra en el bloqueo `if (playerGame && ownBoard == null)` y la condición `!playerGame` del filtro vale `true`, devolviendo la flota completa en lecturas anónimas por compatibilidad con partidas creadas antes de V10. Esto no ocurre nunca en partidas nuevas creadas con autenticación (donde `createGame` ya asigna `board.setPlayer(...)` en la línea 63), y además `joinGame` (líneas 93-95) bloquea con `409` cualquier intento de unirse a una partida heredada sin dueño para impedir partidas mixtas.

### 4.5. Distinción entre falta de autenticación, falta de autorización y regla de estado

Durante las pruebas también comprobamos en local el comportamiento sin token y sin rol `ADMIN` sobre la misma partida `id: 1`:

1. **Rechazo por falta de autenticación (`401 Unauthorized`):**  
   Al enviar `PUT /api/games/1/ships/1` sin cabecera `Bearer` (o con un JWT inválido/caducado en `JwtAuthFilter.doFilterInternal`, líneas 48-52), la petición no supera `SecurityFilterChain` (`anyRequest().authenticated()`, `ApiSecurityConfiguration.java:103`). Actúa `BearerTokenAuthenticationEntryPoint` (línea 105), devolviendo `HTTP 401` sin cuerpo JSON y con cabecera `WWW-Authenticate: Bearer ...` antes de llegar siquiera a `GameController`.

2. **Rechazo por falta de autorización (`403 Forbidden`, en dos niveles distintos):**  
   - **Por rol en el filtro HTTP:** al llamar a `DELETE /api/games/1` con `jugador1` (`ROLE_PLAYER`), `ApiSecurityConfiguration` exige `.hasRole("ADMIN")` (línea 98). El filtro corta el paso antes de ejecutar `GameController.cancel` y despacha `/error` con `403 Forbidden`.  
   - **Por propiedad del recurso en el servicio:** al llamar a `PUT` o `PATCH /api/games/1/ships/1` con `jugador2`, el usuario **sí** está autenticado y supera el filtro HTTP, pero `GameService.ensureShipOwner` (líneas 551-557) comprueba que `board.getPlayer()` es `jugador1` y lanza `AccessDeniedException`, que `GlobalExceptionHandler.forbidden` (`web/GlobalExceptionHandler.java`, líneas 29-32) convierte en `HTTP 403` con `ErrorPayload("FORBIDDEN", "Only the board owner can edit this ship")` (respaldado por `ShipUpdateHttpTest.nonOwnersCannotUpdateShip`).

3. **Rechazo por regla de estado del dominio (`409 Conflict`):**  
   Al enviar `PATCH /api/games/1/ships/1` con `jugador1` después de haber hecho `POST /api/games/1/ready`, el solicitante está autenticado y **es el dueño legítimo** (supera `ensureShipOwner`), pero `ensureFleetEditable` (`GameService.java`, líneas 535-539) detecta `board.isReady() == true` y lanza `IllegalStateException("Confirmed fleet cannot be changed")`. `GlobalExceptionHandler.conflict` (líneas 33-36) traduce `IllegalStateException` a `HTTP 409` con `ErrorPayload("CONFLICT", ...)` (igual que ocurre al intentar editar tras el primer ataque en `ShipUpdateHttpTest.editAfterAttackReturns409ThroughHttp` o atacar fuera de turno en `MultiplayerClosureHttpTest`, líneas 72 y 81).
