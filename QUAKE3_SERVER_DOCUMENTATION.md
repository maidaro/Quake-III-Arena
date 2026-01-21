# Quake III Arena Server Architecture Documentation

## Table of Contents
1. [Overview](#overview)
2. [Directory Structure](#directory-structure)
3. [Core Data Structures](#core-data-structures)
4. [Server Lifecycle](#server-lifecycle)
5. [Main Server Loop](#main-server-loop)
6. [Client Connection Flow](#client-connection-flow)
7. [Network Architecture](#network-architecture)
8. [Snapshot System](#snapshot-system)
9. [Game VM Integration](#game-vm-integration)
10. [Key Components Deep Dive](#key-components-deep-dive)

---

## Overview

The Quake III Arena server is a **dedicated, authoritative server** implementing a client-server architecture with the following key characteristics:

- **Authoritative Server**: All game logic runs on the server; clients are purely presentational
- **UDP-based Networking**: Fast, unreliable transport with a reliable command layer on top
- **Delta Compression**: Efficient bandwidth usage through entity state differencing
- **VM Isolation**: Game logic runs in a virtual machine for security and modding support
- **Snapshot-based**: World state is sent as periodic snapshots to clients

**Technology Stack:**
- Language: C
- Network Protocol: UDP with custom reliability layer
- Architecture: Event-driven main loop
- Code Size: ~8,576 lines across 11 server files

---

## Directory Structure

Server code is located in `code/server/` with the following files:

```
code/server/
├── server.h              (405 lines)  - Main header with data structures
├── sv_main.c             (855 lines)  - Main loop, networking, master server
├── sv_init.c             (695 lines)  - Initialization and map loading
├── sv_client.c         (1,531 lines)  - Client connection management
├── sv_game.c             (981 lines)  - Game VM interface
├── sv_snapshot.c         (682 lines)  - Snapshot generation and delta encoding
├── sv_net_chan.c         (207 lines)  - Network channel management
├── sv_world.c            (691 lines)  - Spatial partitioning and physics
├── sv_bot.c              (635 lines)  - Bot AI management
├── sv_ccmds.c            (762 lines)  - Console commands
└── sv_rankings.c       (1,537 lines)  - Player ranking system
```

---

## Core Data Structures

### 1. serverStatic_t (svs) - Persistent Server State

Located in `server.h:194-210`, this structure persists across map changes:

```c
typedef struct {
    qboolean    initialized;           // sv_init has completed
    int         time;                  // Strictly increasing across level changes
    int         snapFlagServerBit;     // Flipped on each SV_SpawnServer()

    client_t    *clients;              // Array of client structures
    int         numSnapshotEntities;   // Total snapshot entity slots
    int         nextSnapshotEntities;  // Next slot to use
    entityState_t *snapshotEntities;   // Circular buffer of entity states

    int         nextHeartbeatTime;     // Master server heartbeat timing
    challenge_t challenges[MAX_CHALLENGES];  // Anti-DoS connection challenges
    netadr_t    authorizeAddress;      // CD-key authorization server
} serverStatic_t;
```

**Key Points:**
- `svs.time` never resets, providing a monotonic clock
- `clients` array is allocated based on `sv_maxclients` cvar
- `snapshotEntities` is a circular buffer storing entity history for delta compression

### 2. server_t (sv) - Per-Level State

Located in `server.h:54-81`, cleared on each map load:

```c
typedef struct {
    serverState_t   state;           // SS_DEAD, SS_LOADING, or SS_GAME
    qboolean        restarting;      // Send configstrings during SS_LOADING
    int             serverId;        // Changes each server start
    int             checksumFeed;    // For pure server file verification

    int             snapshotCounter; // Incremented for each snapshot
    int             timeResidual;    // Accumulated frame time
    int             nextFrameTime;   // Next world update time

    struct cmodel_s *models[MAX_MODELS];
    char            *configstrings[MAX_CONFIGSTRINGS];
    svEntity_t      svEntities[MAX_GENTITIES];

    sharedEntity_t  *gentities;      // Game entities (from VM)
    int             gentitySize;
    int             num_entities;

    playerState_t   *gameClients;    // Player states (from VM)
    int             gameClientSize;
} server_t;
```

**Key Points:**
- `state` controls what operations are allowed
- `configstrings` store game configuration (map name, player names, etc.)
- `svEntities` are server-side entity wrappers with baseline states
- `gentities` point to game VM memory

### 3. client_t - Per-Client State

Located in `server.h:115-168`, tracks each connected client:

```c
typedef struct client_s {
    clientState_t   state;           // CS_FREE, CS_ZOMBIE, CS_CONNECTED, CS_PRIMED, CS_ACTIVE
    char            userinfo[MAX_INFO_STRING];

    // Reliable command system
    char            reliableCommands[MAX_RELIABLE_COMMANDS][MAX_STRING_CHARS];
    int             reliableSequence;
    int             reliableAcknowledge;

    // Network channel
    netchan_t       netchan;
    int             challenge;

    // Download system
    char            downloadName[MAX_QPATH];
    fileHandle_t    download;
    int             downloadSize;
    int             downloadCount;

    // Snapshot history
    clientSnapshot_t frames[PACKET_BACKUP];  // For delta compression
    int             deltaMessage;

    // Rate limiting
    int             nextSnapshotTime;
    qboolean        rateDelayed;
    int             rate;
    int             snapshotMsec;

    // Timing
    int             lastPacketTime;
    int             ping;
} client_t;
```

**Client State Machine:**
```
CS_FREE → CS_CONNECTED → CS_PRIMED → CS_ACTIVE
                ↓
          CS_ZOMBIE (brief transition before CS_FREE)
```

### 4. clientSnapshot_t - Frame Snapshot

Located in `server.h:87-98`, stores a single frame of game state:

```c
typedef struct {
    int             areabytes;
    byte            areabits[MAX_MAP_AREA_BYTES];  // Portal visibility
    playerState_t   ps;                            // This client's player state
    int             num_entities;
    int             first_entity;                  // Index into circular buffer
    int             messageSent;                   // Timestamp sent
    int             messageAcked;                  // Timestamp acknowledged
    int             messageSize;
} clientSnapshot_t;
```

---

## Server Lifecycle

### Initialization Flow (sv_init.c:560-620)

```
1. SV_Init() - Called once at program startup
   ├── Register all console variables (cvars)
   ├── Add operator commands
   └── Initialize bot library

2. SV_Startup() - Called when first map loads
   ├── Allocate client_t array
   ├── Allocate snapshot entity buffer
   └── Set sv_running cvar to "1"

3. SV_SpawnServer() - Load a specific map
   ├── Shutdown previous game VM
   ├── Clear hunk memory
   ├── Load BSP file (CM_LoadMap)
   ├── Initialize game VM (SV_InitGameProgs)
   ├── Run 3 startup frames
   ├── Create entity baselines
   ├── Send gamestate to connected clients
   └── Transition to SS_GAME state
```

### Map Loading Details (sv_init.c:347-549)

**SV_SpawnServer(char *server, qboolean killBots)**

Key steps in `code/server/sv_init.c`:

```c
// Line 354: Shutdown existing game
SV_ShutdownGameProgs();

// Line 368: Clear memory
Hunk_Clear();

// Line 374-381: Initialize or resize client structures
if (!Cvar_VariableValue("sv_running")) {
    SV_Startup();
} else {
    if (sv_maxclients->modified) {
        SV_ChangeMaxClients();
    }
}

// Line 392: Toggle server bit for client detection
svs.snapFlagServerBit ^= SNAPFLAG_SERVERCOUNT;

// Line 400: Clear per-level data
SV_ClearServer();

// Line 409-411: New checksum feed for pure servers
sv.checksumFeed = (((int)rand() << 16) ^ rand()) ^ Com_Milliseconds();
FS_Restart(sv.checksumFeed);

// Line 413: Load BSP collision map
CM_LoadMap(va("maps/%s.bsp", server), qfalse, &checksum);

// Line 421-424: Generate unique server ID
sv.serverId = com_frameTime;
Cvar_Set("sv_serverid", va("%i", sv.serverId));

// Line 435: Initialize game VM
SV_InitGameProgs();

// Line 441-445: Run startup frames
for (i = 0; i < 3; i++) {
    VM_Call(gvm, GAME_RUN_FRAME, svs.time);
    SV_BotFrame(svs.time);
    svs.time += 100;
}

// Line 448: Create baselines for delta compression
SV_CreateBaseline();
```

### Shutdown Flow (sv_init.c:663-694)

```
SV_Shutdown(char *finalmsg)
├── Send final message to all clients
├── Remove operator commands
├── Notify master servers
├── Shutdown game VM
├── Free client structures
└── Set sv_running to "0"
```

---

## Main Server Loop

### SV_Frame() - Core Loop (sv_main.c:751-852)

Called every engine frame with elapsed milliseconds:

```c
void SV_Frame(int msec) {
    // 1. Check kill/pause conditions
    if (sv_killserver->integer) {
        SV_Shutdown("Server was killed.\n");
        return;
    }
    if (SV_CheckPaused()) return;

    // 2. Calculate frame timing (based on sv_fps)
    frameMsec = 1000 / sv_fps->integer;
    sv.timeResidual += msec;

    if (sv.timeResidual < frameMsec) {
        NET_Sleep(frameMsec - sv.timeResidual);
        return;
    }

    // 3. Update configstrings if cvars changed
    if (cvar_modifiedFlags & CVAR_SERVERINFO) {
        SV_SetConfigstring(CS_SERVERINFO, Cvar_InfoString(CVAR_SERVERINFO));
    }

    // 4. Calculate client pings
    SV_CalcPings();

    // 5. Run game simulation in chunks
    while (sv.timeResidual >= frameMsec) {
        sv.timeResidual -= frameMsec;
        svs.time += frameMsec;

        // Call game VM
        VM_Call(gvm, GAME_RUN_FRAME, svs.time);
    }

    // 6. Check for client timeouts
    SV_CheckTimeouts();

    // 7. Send snapshots to clients
    SV_SendClientMessages();

    // 8. Master server heartbeat (every 5 minutes)
    SV_MasterHeartbeat();
}
```

### Frame Rate Control

Default: **sv_fps 20** (50ms per frame)

The `sv_fps` cvar controls simulation rate:
- Higher values = more responsive but higher CPU usage
- Lower values = less CPU but choppier gameplay
- Typically 20-30 for internet servers, up to 40 for LAN

### Time Management

```c
// Prevent integer overflow (every 23 days)
if (svs.time > 0x70000000) {
    SV_Shutdown("Restarting server due to time wrapping");
    Cbuf_AddText("vstr nextmap\n");
    return;
}
```

---

## Client Connection Flow

### Complete Connection Sequence

The connection process involves multiple steps for anti-spoofing and authorization:

#### 1. Challenge Request (sv_client.c:45-135)

**SV_GetChallenge(netadr_t from)**

```
Client                           Server
   |                                |
   |-------- "getchallenge" ------->|
   |                                | Check if IP already has challenge
   |                                | Generate random challenge number
   |                                |
   | (If not LAN)                   |
   |                                |-------- "getIpAuthorize" ------>| Auth Server
   |                                |                                 |
   |                                |<------- "ipAuthorize" ----------|
   |                                |
   |<---- "challengeResponse" ------|
```

Key code in `sv_client.c:75-80`:
```c
challenge->challenge = ((rand() << 16) ^ rand()) ^ svs.time;
challenge->adr = from;
challenge->firstTime = svs.time;
challenge->connected = qfalse;
```

**Anti-DoS Protection:**
- Large challenge array (MAX_CHALLENGES = 1024)
- Prevents IP spoofing attacks
- 5-second timeout for auth server response

#### 2. Authorization (sv_client.c:146-215)

**SV_AuthorizeIpPacket(netadr_t from)**

Auth server responds with:
- `accept` - Client authorized, send challenge
- `deny` - CD-key in use or invalid
- `demo` - Demo client connecting
- `unknown` - Still checking

#### 3. Direct Connection (sv_client.c:229-550)

**SV_DirectConnect(netadr_t from)**

```c
// Validate protocol version
version = atoi(Info_ValueForKey(userinfo, "protocol"));
if (version != PROTOCOL_VERSION) {
    NET_OutOfBandPrint(NS_SERVER, from, "print\nServer uses protocol version %i.\n", PROTOCOL_VERSION);
    return;
}

// Verify challenge
challenge = atoi(Info_ValueForKey(userinfo, "challenge"));
// ... challenge verification logic ...

// Find free client slot
for (i = sv_privateClients->integer; i < sv_maxclients->integer; i++) {
    cl = &svs.clients[i];
    if (cl->state == CS_FREE) break;
}

// Initialize client
cl->state = CS_CONNECTED;
cl->challenge = challenge;
Netchan_Setup(NS_SERVER, &cl->netchan, from, qport);

// Ask game VM if connection allowed
denied = VM_ExplicitArgPtr(gvm, VM_Call(gvm, GAME_CLIENT_CONNECT, clientNum, qtrue, qfalse));
if (denied) {
    NET_OutOfBandPrint(NS_SERVER, from, "print\n%s\n", denied);
    return;
}
```

#### 4. Client Enters World (sv_client.c:800-900)

**SV_ClientEnterWorld(client_t *client, usercmd_t *cmd)**

```c
client->state = CS_ACTIVE;
client->deltaMessage = -1;
client->nextSnapshotTime = svs.time;

// Notify game VM
VM_Call(gvm, GAME_CLIENT_BEGIN, client - svs.clients);
```

### Client State Transitions

```
CS_FREE       - Slot available for new connection
    ↓
CS_CONNECTED  - TCP-like connection established, awaiting gamestate
    ↓
CS_PRIMED     - Gamestate sent, client loading
    ↓
CS_ACTIVE     - Fully in game, receiving snapshots
    ↓
CS_ZOMBIE     - Disconnected, keeping slot for reliable message resends
    ↓
CS_FREE       - After sv_zombietime seconds
```

### Connection Security Features

1. **Challenge-Response System** - Prevents IP spoofing
2. **CD-Key Authorization** - Third-party auth server validation
3. **Reconnect Limiting** - `sv_reconnectlimit` prevents rapid reconnections
4. **Protocol Version Check** - Ensures client/server compatibility
5. **Private Client Slots** - Reserved slots requiring password

---

## Network Architecture

### Network Channel (netchan_t)

Provides reliable messaging over unreliable UDP:

```c
typedef struct {
    netsrc_t    sock;
    int         dropped;              // Packets dropped in transit
    netadr_t    remoteAddress;
    int         qport;                // For NAT router identification

    int         incomingSequence;
    int         outgoingSequence;

    // Reliable message buffer
    int         reliableSequence;
    int         reliableAcknowledge;
    // ... fragmentation support ...
} netchan_t;
```

### Packet Structure

**Outgoing Packet Format:**
```
[4 bytes] Sequence number (high bit = fragment)
[2 bytes] qport
[Reliable commands if any]
[Snapshot data]
```

### Message Types

**Connectionless (OOB) Messages:**
- Start with 4 bytes of 0xFF
- Used for: `getchallenge`, `connect`, `getstatus`, `getinfo`, `rcon`

**Game Messages:**
- Sequenced packets
- Delta-compressed snapshots
- Reliable server commands

### Reliable Command System (sv_main.c:128-153)

**SV_AddServerCommand(client_t *client, const char *cmd)**

Ensures critical commands are delivered:

```c
client->reliableSequence++;

// Check for overflow (connection dropped if too many pending)
if (client->reliableSequence - client->reliableAcknowledge == MAX_RELIABLE_COMMANDS + 1) {
    SV_DropClient(client, "Server command overflow");
    return;
}

index = client->reliableSequence & (MAX_RELIABLE_COMMANDS - 1);
Q_strncpyz(client->reliableCommands[index], cmd, sizeof(client->reliableCommands[index]));
```

**Reliable commands include:**
- `cs` - Configstring updates
- `print` - Console messages
- `chat` - Chat messages
- `disconnect` - Disconnect notification

---

## Snapshot System

### Purpose

Efficiently transmit world state updates to clients using **delta compression**.

### Snapshot Generation (sv_snapshot.c)

#### SV_BuildClientSnapshot()

For each client, build a snapshot containing:

1. **Player State (playerState_t)** - This client's view
2. **Visible Entities** - All entities in potentially visible set (PVS)
3. **Area Bits** - Portal visibility information

#### Delta Encoding Process (sv_snapshot.c:54-112)

**SV_EmitPacketEntities(clientSnapshot_t *from, clientSnapshot_t *to, msg_t *msg)**

```c
// Merge old and new entity lists
while (newindex < to->num_entities || oldindex < from_num_entities) {
    if (newnum == oldnum) {
        // Entity exists in both - send delta
        MSG_WriteDeltaEntity(msg, oldent, newent, qfalse);
        oldindex++;
        newindex++;
    }
    else if (newnum < oldnum) {
        // New entity - delta from baseline
        MSG_WriteDeltaEntity(msg, &sv.svEntities[newnum].baseline, newent, qtrue);
        newindex++;
    }
    else if (newnum > oldnum) {
        // Entity removed - send NULL
        MSG_WriteDeltaEntity(msg, oldent, NULL, qtrue);
        oldindex++;
    }
}
```

### Snapshot Frame (sv_snapshot.c:121-197)

**SV_WriteSnapshotToClient(client_t *client, msg_t *msg)**

```c
// Find previous frame for delta compression
if (client->deltaMessage <= 0) {
    oldframe = NULL;  // Full update
} else {
    oldframe = &client->frames[client->deltaMessage & PACKET_MASK];
}

MSG_WriteByte(msg, svc_snapshot);
MSG_WriteLong(msg, svs.time);          // Server time
MSG_WriteByte(msg, lastframe);         // Frame we're delta'ing from
MSG_WriteByte(msg, snapFlags);         // Various flags

// Portal visibility
MSG_WriteByte(msg, frame->areabytes);
MSG_WriteData(msg, frame->areabits, frame->areabytes);

// Delta encode player state
MSG_WriteDeltaPlayerstate(msg, &oldframe->ps, &frame->ps);

// Delta encode entities
SV_EmitPacketEntities(oldframe, frame, msg);
```

### Rate Limiting

Each client has configurable rate:

```c
// Calculate when next snapshot should be sent
if (client->rateDelayed) {
    client->nextSnapshotTime = svs.time + client->rate;
} else {
    client->nextSnapshotTime = svs.time + client->snapshotMsec;
}
```

**Cvars:**
- `sv_maxRate` - Maximum bytes/second per client
- `rate` (client cvar) - Client's requested rate

### Bandwidth Optimization

1. **Delta Compression** - Only changed fields sent
2. **Baseline States** - New entities delta from baseline
3. **PVS Culling** - Only visible entities sent
4. **Portal Area Bits** - Fine-grained visibility
5. **Huffman Compression** - Additional compression layer

---

## Game VM Integration

### Virtual Machine Isolation

Game logic runs in a sandboxed VM for:
- **Security** - Prevents malicious mod code
- **Portability** - Same bytecode on all platforms
- **Modding** - Easy to replace game logic

### VM Interface (sv_game.c)

#### Game Entry Points

```c
typedef enum {
    GAME_INIT,                    // One-time initialization
    GAME_SHUTDOWN,                // Cleanup
    GAME_CLIENT_CONNECT,          // Client connecting
    GAME_CLIENT_BEGIN,            // Client entering game
    GAME_CLIENT_USERINFO_CHANGED, // Name/model changed
    GAME_CLIENT_DISCONNECT,       // Client leaving
    GAME_CLIENT_COMMAND,          // Client console command
    GAME_CLIENT_THINK,            // Process client input
    GAME_RUN_FRAME,               // Main game tick
    // ... more entry points ...
} gameExport_t;
```

#### Calling Game Code

```c
// Example: Run game frame
VM_Call(gvm, GAME_RUN_FRAME, svs.time);

// Example: Client connecting
denied = VM_ExplicitArgPtr(gvm, VM_Call(gvm, GAME_CLIENT_CONNECT, clientNum, qtrue, qfalse));
if (denied) {
    SV_DropClient(&svs.clients[clientNum], denied);
}
```

### Shared Entity System

**Two-way communication:**

```c
// Server → Game: Entity access
sharedEntity_t *SV_GentityNum(int num) {
    return (sharedEntity_t *)((byte *)sv.gentities + sv.gentitySize * num);
}

// Game → Server: Send command
void SV_GameSendServerCommand(int clientNum, const char *text) {
    SV_SendServerCommand(svs.clients + clientNum, "%s", text);
}
```

### VM System Calls

Game code calls back to server for:
- `G_LOCATE_ENTITY` - Find entity by number
- `G_DROP_CLIENT` - Kick player
- `G_SEND_SERVER_COMMAND` - Send message
- `G_SET_CONFIGSTRING` - Update config
- `FS_*` - File operations
- `BOTLIB_*` - Bot AI functions

---

## Key Components Deep Dive

### 1. World Management (sv_world.c)

**Spatial Partitioning:**

The server uses sector-based spatial partitioning for efficient collision detection:

```c
typedef struct worldSector_s {
    int axis;                // -1 = leaf node
    float dist;
    struct worldSector_s *children[2];
    svEntity_t *entities;    // Linked list of entities
} worldSector_t;
```

**Key Functions:**

```c
// Link entity into world
void SV_LinkEntity(sharedEntity_t *ent);

// Find entities in bounding box
int SV_AreaEntities(const vec3_t mins, const vec3_t maxs, int *entityList, int maxcount);

// Perform collision trace
void SV_Trace(trace_t *results, const vec3_t start, vec3_t mins, vec3_t maxs,
              const vec3_t end, int passEntityNum, int contentmask, int capsule);
```

### 2. Console Commands (sv_ccmds.c)

**Server Operator Commands:**

```c
void SV_AddOperatorCommands(void) {
    Cmd_AddCommand("heartbeat", SV_Heartbeat_f);
    Cmd_AddCommand("kick", SV_Kick_f);
    Cmd_AddCommand("clientkick", SV_KickNum_f);
    Cmd_AddCommand("status", SV_Status_f);
    Cmd_AddCommand("serverinfo", SV_Serverinfo_f);
    Cmd_AddCommand("systeminfo", SV_Systeminfo_f);
    Cmd_AddCommand("dumpuser", SV_DumpUser_f);
    Cmd_AddCommand("map_restart", SV_MapRestart_f);
    Cmd_AddCommand("map", SV_Map_f);
    // ... more commands ...
}
```

### 3. Master Server Communication (sv_main.c:214-287)

**Heartbeat System:**

```c
#define HEARTBEAT_MSEC 300*1000  // Every 5 minutes

void SV_MasterHeartbeat(void) {
    // Only dedicated internet servers
    if (!com_dedicated || com_dedicated->integer != 2) return;

    if (svs.time < svs.nextHeartbeatTime) return;
    svs.nextHeartbeatTime = svs.time + HEARTBEAT_MSEC;

    for (i = 0; i < MAX_MASTER_SERVERS; i++) {
        if (!sv_master[i]->string[0]) continue;

        // Resolve DNS if needed
        if (sv_master[i]->modified) {
            NET_StringToAdr(sv_master[i]->string, &adr[i]);
            sv_master[i]->modified = qfalse;
        }

        NET_OutOfBandPrint(NS_SERVER, adr[i], "heartbeat %s\n", HEARTBEAT_GAME);
    }
}
```

**Master servers:**
- Track available game servers
- Provide server browser listings
- Default: `sv_master1` = id Software's master server

### 4. Bot Management (sv_bot.c)

**Bot AI Integration:**

```c
// Allocate bot client slot
int SV_BotAllocateClient(void) {
    for (i = 0; i < sv_maxclients->integer; i++) {
        cl = &svs.clients[i];
        if (cl->state == CS_FREE) {
            cl->state = CS_ACTIVE;
            cl->netchan.remoteAddress.type = NA_BOT;
            return i;
        }
    }
    return -1;
}

// Run bot AI
void SV_BotFrame(int time) {
    if (!bot_enable->integer) return;
    BotAIStartFrame(time);
}
```

### 5. Download System (sv_client.c)

**File Downloads to Clients:**

Allows clients to download missing pk3 files:

```c
// Check if client needs files
if (sv_allowDownload->integer) {
    // Parse download request
    // Open file
    // Send blocks with window-based flow control
    // Track acknowledgments
}
```

**Features:**
- Windowed transmission (MAX_DOWNLOAD_WINDOW blocks)
- Block acknowledgment
- Rate limiting
- UDP hole punching support

### 6. Pure Server System

**File Verification:**

```c
// Set pure mode
sv_pure = Cvar_Get("sv_pure", "1", CVAR_SYSTEMINFO);

// Send loaded pak checksums
p = FS_LoadedPakChecksums();
Cvar_Set("sv_paks", p);

p = FS_LoadedPakNames();
Cvar_Set("sv_pakNames", p);
```

**Purpose:**
- Prevents client-side cheating
- Ensures all clients use same data files
- Validates pk3 checksums

---

## Configuration Variables (CVars)

### Server Info (Visible to Clients)

| Cvar | Default | Description |
|------|---------|-------------|
| `sv_hostname` | "noname" | Server name in browser |
| `sv_maxclients` | 8 | Maximum player count |
| `sv_maxRate` | 0 | Maximum bytes/sec per client |
| `sv_pure` | 1 | Enforce pure server mode |
| `sv_floodProtect` | 1 | Protect against chat flooding |
| `g_gametype` | 0 | Game type (0=FFA, 1=Tournament, etc.) |

### Server Operation

| Cvar | Default | Description |
|------|---------|-------------|
| `sv_fps` | 20 | Server simulation rate |
| `sv_timeout` | 200 | Seconds before client timeout |
| `sv_zombietime` | 2 | Seconds to keep zombie clients |
| `rconPassword` | "" | Remote console password |
| `sv_privatePassword` | "" | Password for private slots |
| `sv_allowDownload` | 0 | Allow client file downloads |

### Network

| Cvar | Default | Description |
|------|---------|-------------|
| `sv_minPing` | 0 | Minimum ping requirement |
| `sv_maxPing` | 0 | Maximum ping allowed |
| `sv_reconnectlimit` | 3 | Seconds between reconnects |
| `sv_lanForceRate` | 1 | Force high rate on LAN |

---

## Architecture Patterns

### 1. Event-Driven Design

Server responds to events:
- Network packets → `SV_PacketEvent()`
- Timer ticks → `SV_Frame()`
- Console commands → Command handlers

### 2. Delta State Replication

Only changes transmitted:
- Entity baselines stored
- Each snapshot delta'd from previous
- Huge bandwidth savings

### 3. Authoritative Server

All game logic on server:
- Clients send input commands
- Server simulates world
- Server sends state snapshots
- Client prediction for smoothness

### 4. Separation of Concerns

Clear module boundaries:
- `sv_init.c` - Lifecycle
- `sv_main.c` - Core loop
- `sv_client.c` - Client management
- `sv_snapshot.c` - State transmission
- `sv_game.c` - VM interface

### 5. Reliable Layer Over UDP

Custom reliability:
- Sequenced packets
- Acknowledgments
- Selective retransmission
- Out-of-order handling

---

## Performance Considerations

### Frame Budget

At **20 fps** (sv_fps 20):
- 50ms per frame available
- Must complete:
  - Game simulation
  - Snapshot generation
  - Network transmission
  - Bot AI updates

### Memory Usage

**Per Client (approximate):**
- client_t: ~4KB
- Snapshot history (PACKET_BACKUP=32 frames): ~100KB
- Total: ~100-150KB per client

**Server Static:**
- Snapshot entity buffer: depends on sv_maxclients
  - Dedicated: `sv_maxclients * PACKET_BACKUP * 64 entities`
  - Listen: `sv_maxclients * 4 * 64 entities`

### Network Optimization

**Snapshot rate vs. Bandwidth:**
- Higher sv_fps = more snapshots = smoother but more bandwidth
- Client `snapshotMsec` can request less frequent updates
- Rate limiting prevents server overload

---

## Security Features

### 1. Challenge-Response System
Prevents IP spoofing and connection flooding

### 2. VM Sandboxing
Game code cannot access system directly

### 3. Pure Server Mode
Prevents client-side file modifications

### 4. CD-Key Authorization
Third-party validation server

### 5. Flood Protection
Rate limits commands and chat

### 6. Input Validation
Userinfo strings sanitized and validated

### 7. Overflow Protection
Reliable command buffer overflow detection

---

## Common Workflows

### Starting a Server

```
1. Engine calls SV_Init()
2. User executes: map <mapname>
3. SV_SpawnServer() loads map
4. Server enters SS_GAME state
5. Binds to network port
6. Sends heartbeat to master servers
7. Ready for client connections
```

### Client Joining

```
1. Client sends "getchallenge"
2. Server sends challenge number
3. Client sends "connect" with challenge
4. Server validates and allocates slot
5. Server sends gamestate
6. Client loads and sends "begin"
7. Server transitions client to CS_ACTIVE
8. Client receives snapshots
```

### Player Action

```
1. Client sends usercmd_t (movement input)
2. Server receives in SV_ExecuteClientMessage()
3. Passed to game VM via GAME_CLIENT_THINK
4. VM updates player entity
5. Next snapshot includes updated state
6. All clients receive entity update
```

---

## File References

### Key Code Locations

**Server initialization:** `code/server/sv_init.c:560` (SV_Init)
**Main loop:** `code/server/sv_main.c:751` (SV_Frame)
**Client connection:** `code/server/sv_client.c:229` (SV_DirectConnect)
**Snapshot generation:** `code/server/sv_snapshot.c:121` (SV_WriteSnapshotToClient)
**Delta encoding:** `code/server/sv_snapshot.c:54` (SV_EmitPacketEntities)
**VM interface:** `code/server/sv_game.c` (entire file)
**World physics:** `code/server/sv_world.c` (entire file)

### Data Structures

**serverStatic_t:** `code/server/server.h:194`
**server_t:** `code/server/server.h:54`
**client_t:** `code/server/server.h:115`
**clientSnapshot_t:** `code/server/server.h:87`
**svEntity_t:** `code/server/server.h:36`

---

## Summary

The Quake III Arena server is a sophisticated, **authoritative game server** with:

✅ **Robust Architecture** - Clear separation of concerns
✅ **Efficient Networking** - Delta compression, reliable UDP
✅ **Secure Design** - VM isolation, anti-cheat measures
✅ **Scalable** - Handles 64+ clients with low latency
✅ **Extensible** - VM system enables total conversion mods

**Design Philosophy:**
- Server has final authority on all game state
- Clients are "dumb terminals" rendering server state
- Bandwidth efficiency through delta encoding
- Security through validation and sandboxing

This architecture became the foundation for many subsequent multiplayer games and remains a excellent reference for client-server game networking.
