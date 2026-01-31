# Game Server Development - Standard Operating Procedure (SOP)

**Project:** Modern Game Server Inspired by Quake III Arena Architecture
**Version:** 1.0
**Date:** 2026-01-23
**Status:** Planning Phase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture Goals](#architecture-goals)
3. [Phase 1: Memory Model Design](#phase-1-memory-model-design)
4. [Phase 2: Client and Object Pool Model](#phase-2-client-and-object-pool-model)
5. [Phase 3: Thread Pool and Management](#phase-3-thread-pool-and-management)
6. [Phase 4: Network Protocol Design](#phase-4-network-protocol-design)
7. [Phase 5: Network Handlers](#phase-5-network-handlers)
8. [Phase 6: Network Protocol Serializer](#phase-6-network-protocol-serializer)
9. [Phase 7: Quake III-Inspired Features](#phase-7-quake-iii-inspired-features)
10. [Quality Assurance](#quality-assurance)
11. [Documentation Requirements](#documentation-requirements)
12. [Success Criteria](#success-criteria)

---

## Project Overview

### Purpose
Develop a modern, scalable game server architecture inspired by the proven design patterns of Quake III Arena, incorporating contemporary best practices in memory management, threading, and network programming.

### Scope
- **In Scope:** Architecture design, memory models, networking, threading, serialization
- **Out of Scope:** Game logic implementation, client rendering, audio systems
- **Target Platform:** Cross-platform (Linux, Windows, macOS)
- **Language:** C++ (C++17 or later recommended)

### References
- Quake III Arena source code analysis (QUAKE3_SERVER_DOCUMENTATION.md)
- Industry best practices for game server architecture
- Modern networking protocols and patterns

---

## Architecture Goals

### Primary Objectives

1. **Performance**
   - Support 100+ concurrent players with <50ms tick rate
   - Minimize memory allocations during runtime
   - Efficient CPU usage through thread pooling

2. **Reliability**
   - Robust network protocol handling packet loss and reordering
   - Graceful degradation under load
   - Recovery from transient failures

3. **Scalability**
   - Horizontal scaling through server clustering
   - Efficient resource management
   - Load balancing capabilities

4. **Security**
   - DDoS protection mechanisms
   - Input validation and sanitization
   - Sandboxed game logic execution

5. **Maintainability**
   - Clear separation of concerns
   - Comprehensive documentation
   - Testable architecture

### Design Principles

- **Zero-Copy Where Possible:** Minimize data copying in hot paths
- **Lock-Free Design:** Prefer lock-free data structures for shared state
- **RAII:** Resource Acquisition Is Initialization for memory safety
- **Data-Oriented Design:** Structure data for cache efficiency
- **Fail-Fast:** Detect errors early and clearly

---

## Phase 1: Memory Model Design

### Objectives
Design a memory management system that minimizes runtime allocations and fragmentation while maximizing cache efficiency.

### 1.1 Memory Architecture Design

#### 1.1.1 Memory Zones
**Inspired by:** Quake III's Hunk/Zone memory system

**Design Requirements:**
- [ ] Define memory zone types:
  - **Static Zone:** Server lifetime allocations (never freed)
  - **Level Zone:** Map/level lifetime allocations (freed on map change)
  - **Frame Zone:** Per-frame temporary allocations (cleared each frame)
  - **Dynamic Zone:** General purpose allocations (malloc/free)

**Decision Points:**
- Zone sizes and growth strategies
- Alignment requirements (16-byte, 64-byte for cache lines)
- Overflow handling policies

**Deliverables:**
```cpp
// Example interface design
class MemoryZone {
public:
    virtual void* Allocate(size_t size, size_t alignment = 16) = 0;
    virtual void Free(void* ptr) = 0;
    virtual void Reset() = 0;
    virtual size_t GetUsedBytes() const = 0;
    virtual size_t GetCapacityBytes() const = 0;
};

class StaticZone : public MemoryZone { /* ... */ };
class LevelZone : public MemoryZone { /* ... */ };
class FrameZone : public MemoryZone { /* ... */ };
```

#### 1.1.2 Stack Allocator
**Purpose:** Ultra-fast temporary allocations

**Design Requirements:**
- [ ] Linear allocation (bump pointer)
- [ ] Scope-based markers for bulk deallocation
- [ ] Thread-local storage support
- [ ] Overflow detection

**Deliverables:**
```cpp
class StackAllocator {
public:
    void* Allocate(size_t size);
    Marker GetMarker();
    void FreeToMarker(Marker marker);

private:
    uint8_t* buffer_;
    size_t capacity_;
    size_t offset_;
};
```

#### 1.1.3 Pool Allocator
**Purpose:** Fixed-size object allocation without fragmentation

**Design Requirements:**
- [ ] Template-based for type safety
- [ ] Free-list implementation
- [ ] Configurable growth policy
- [ ] Debug mode validation (double-free detection)

**Deliverables:**
```cpp
template<typename T, size_t ChunkSize = 64>
class PoolAllocator {
public:
    T* Allocate();
    void Free(T* obj);
    size_t GetActiveCount() const;
    size_t GetCapacity() const;

private:
    struct Chunk;
    std::vector<Chunk*> chunks_;
    T* freeList_;
};
```

### 1.2 Custom Allocator Strategy

#### 1.2.1 STL Container Allocators
**Design Requirements:**
- [ ] Custom allocator adapters for std::vector, std::unordered_map
- [ ] Zone-aware allocations
- [ ] Move semantics support

**Example:**
```cpp
template<typename T>
class ZoneAllocator {
public:
    using value_type = T;

    ZoneAllocator(MemoryZone* zone) : zone_(zone) {}

    T* allocate(size_t n) {
        return static_cast<T*>(zone_->Allocate(n * sizeof(T)));
    }

    void deallocate(T* p, size_t n) {
        zone_->Free(p);
    }

private:
    MemoryZone* zone_;
};

// Usage
using EntityVector = std::vector<Entity, ZoneAllocator<Entity>>;
```

### 1.3 Memory Profiling

#### 1.3.1 Instrumentation
**Design Requirements:**
- [ ] Allocation tracking (size, count, call stack)
- [ ] Memory usage reporting per zone
- [ ] Leak detection
- [ ] Fragmentation metrics

**Deliverables:**
```cpp
struct MemoryStats {
    size_t totalAllocations;
    size_t totalFrees;
    size_t activeBytes;
    size_t peakBytes;
    std::unordered_map<std::string, size_t> allocationsByType;
};

class MemoryProfiler {
public:
    static void RecordAllocation(const char* type, size_t size);
    static void RecordFree(const char* type, size_t size);
    static MemoryStats GetStats();
    static void GenerateReport(std::ostream& out);
};
```

### 1.4 Testing Requirements

- [ ] Unit tests for each allocator type
- [ ] Stress tests (allocate/free millions of objects)
- [ ] Multi-threaded safety tests
- [ ] Memory leak tests with Valgrind/ASan
- [ ] Benchmark comparisons vs. malloc/free

### 1.5 Documentation Deliverables

- [ ] Memory architecture diagram
- [ ] Zone usage guidelines
- [ ] API reference documentation
- [ ] Performance benchmarks
- [ ] Migration guide from standard allocators

---

## Phase 2: Client and Object Pool Model

### Objectives
Design efficient client management and entity object pooling systems inspired by Quake III's client_t and entity management.

### 2.1 Client State Management

#### 2.1.1 Client Structure Design
**Inspired by:** Quake III's client_t structure

**Design Requirements:**
- [ ] Define client lifecycle states
- [ ] Connection management data
- [ ] Snapshot history for delta compression
- [ ] Reliable command queue
- [ ] Rate limiting state

**Deliverables:**
```cpp
enum class ClientState {
    Free,       // Slot available
    Connecting, // Challenge sent, awaiting connect
    Connected,  // TCP-like connection established
    Active,     // In-game, receiving snapshots
    Zombie      // Disconnected, keeping slot for retransmits
};

struct ClientSnapshot {
    uint32_t sequenceNumber;
    uint32_t serverTime;
    std::vector<EntityState> entities;
    PlayerState playerState;
    uint32_t sentTime;
    uint32_t ackedTime;
};

class Client {
public:
    // Identity
    uint32_t clientId;
    ClientState state;
    std::string name;
    std::string userInfo;

    // Network
    NetworkAddress address;
    uint32_t challenge;
    uint32_t qport;

    // Reliable messaging
    RingBuffer<std::string, 64> reliableCommands;
    uint32_t reliableSequence;
    uint32_t reliableAcknowledge;

    // Snapshot history
    std::array<ClientSnapshot, 32> snapshots; // PACKET_BACKUP
    uint32_t lastAckedSnapshot;

    // Rate limiting
    uint32_t nextSnapshotTime;
    uint32_t rateLimit; // bytes per second
    bool rateDelayed;

    // Timing
    uint32_t lastPacketTime;
    uint32_t ping;

    // Game state
    void* gameClient; // Opaque pointer to game-specific data
};
```

#### 2.1.2 Client Pool
**Design Requirements:**
- [ ] Fixed-size array of clients (e.g., MAX_CLIENTS = 256)
- [ ] Fast allocation/deallocation
- [ ] Iteration support for active clients
- [ ] Client ID generation (handle recycling)

**Deliverables:**
```cpp
class ClientManager {
public:
    ClientManager(size_t maxClients, MemoryZone* zone);

    // Lifecycle
    Client* AllocateClient(const NetworkAddress& addr);
    void FreeClient(Client* client);
    Client* GetClientById(uint32_t clientId);
    Client* GetClientByAddress(const NetworkAddress& addr);

    // Iteration
    template<typename Func>
    void ForEachActiveClient(Func&& func);

    size_t GetActiveCount() const;
    size_t GetMaxClients() const;

private:
    std::vector<Client> clients_;
    std::vector<uint32_t> freeIndices_;
    size_t activeCount_;
};
```

### 2.2 Entity Object Pool

#### 2.2.1 Entity Design
**Inspired by:** Quake III's sharedEntity_t and entityState_t

**Design Requirements:**
- [ ] Separate entity state for network replication
- [ ] Server-side entity logic data
- [ ] Entity type hierarchy
- [ ] Baseline states for delta compression

**Deliverables:**
```cpp
// Network-replicated state (small, cache-friendly)
struct EntityState {
    uint32_t entityId;
    uint32_t entityType;

    // Transform
    Vector3 position;
    Quaternion rotation;
    Vector3 velocity;

    // Network optimization
    uint16_t eFlags;      // Entity flags
    uint8_t solidType;    // Collision type
    uint8_t team;

    // Type-specific data (union for space efficiency)
    union {
        struct { uint32_t health; uint32_t armor; } player;
        struct { uint32_t modelIndex; } static_entity;
        struct { uint32_t targetId; } projectile;
    } typeData;
};

// Server-side entity (larger, logic-focused)
struct Entity {
    EntityState state;
    EntityState baseline; // For delta compression

    // Spatial partitioning
    AABB bounds;
    uint32_t sectorNode;
    Entity* nextInSector;

    // Gameplay
    uint32_t ownerClientId;
    uint32_t targetEntityId;
    float nextThinkTime;

    // Flags
    bool inUse;
    bool linked; // In spatial database

    // Game-specific data
    void* gameEntity; // Opaque pointer
};
```

#### 2.2.2 Entity Pool
**Design Requirements:**
- [ ] Fixed-size pool (e.g., MAX_ENTITIES = 2048)
- [ ] Handle-based access (ID validation)
- [ ] Generation counters to detect stale references
- [ ] Efficient iteration over active entities

**Deliverables:**
```cpp
struct EntityHandle {
    uint32_t index : 16;
    uint32_t generation : 16;

    bool IsValid() const { return index != 0xFFFF; }
    static EntityHandle Invalid() { return {0xFFFF, 0}; }
};

class EntityPool {
public:
    EntityPool(size_t maxEntities, MemoryZone* zone);

    // Lifecycle
    EntityHandle CreateEntity(uint32_t entityType);
    void DestroyEntity(EntityHandle handle);
    Entity* GetEntity(EntityHandle handle);
    const Entity* GetEntity(EntityHandle handle) const;

    // Iteration
    template<typename Func>
    void ForEachActiveEntity(Func&& func);

    // Spatial queries
    void GetEntitiesInBounds(const AABB& bounds, std::vector<EntityHandle>& out);

    size_t GetActiveCount() const;

private:
    std::vector<Entity> entities_;
    std::vector<uint16_t> generations_;
    std::vector<uint32_t> freeList_;
    size_t activeCount_;
};
```

### 2.3 Snapshot Entity Buffer

#### 2.3.1 Circular Buffer Design
**Inspired by:** Quake III's svs.snapshotEntities

**Design Requirements:**
- [ ] Large circular buffer for entity state history
- [ ] Indexed by snapshot sequence number
- [ ] Configurable size based on player count
- [ ] Efficient rollover handling

**Deliverables:**
```cpp
class SnapshotEntityBuffer {
public:
    SnapshotEntityBuffer(size_t capacity, MemoryZone* zone);

    // Add entities for a snapshot
    uint32_t BeginSnapshot();
    void AddEntity(const EntityState& state);
    void EndSnapshot();

    // Retrieve entities for delta compression
    const EntityState* GetSnapshotEntities(uint32_t snapshotIndex, size_t& count) const;

    size_t GetCapacity() const;
    uint32_t GetOldestValidSnapshot() const;

private:
    std::vector<EntityState> buffer_;
    uint32_t nextIndex_;
    uint32_t oldestIndex_;
};
```

### 2.4 Testing Requirements

- [ ] Client allocation/deallocation stress tests
- [ ] Entity pool handle validation tests
- [ ] Snapshot buffer overflow tests
- [ ] Multi-threaded access patterns
- [ ] Memory footprint validation

### 2.5 Documentation Deliverables

- [ ] Client state machine diagram
- [ ] Entity lifecycle documentation
- [ ] Pool sizing guidelines
- [ ] Handle validation best practices
- [ ] API usage examples

---

## Phase 3: Thread Pool and Management

### Objectives
Design a thread pool architecture for parallel processing of game server tasks while maintaining deterministic game simulation.

### 3.1 Threading Model

#### 3.1.1 Architecture Decision
**Design Requirements:**
- [ ] Choose threading model:
  - **Option A:** Single main thread + worker pool (Quake III style)
  - **Option B:** Multiple simulation threads (partition game world)
  - **Option C:** Fiber/coroutine-based cooperative multitasking

**Recommended:** Option A with task-based parallelism

**Rationale:**
- Deterministic game simulation (single-threaded)
- Parallel tasks for non-simulation work (I/O, serialization)
- Simpler reasoning about state

#### 3.1.2 Thread Roles

**Main Thread:**
- Game simulation (authoritative)
- Client state updates
- Entity updates

**Worker Threads:**
- Network I/O (send/receive)
- Packet serialization/deserialization
- Snapshot generation
- Compression/decompression
- File I/O

### 3.2 Task System Design

#### 3.2.1 Task Definition
**Design Requirements:**
- [ ] Lightweight task abstraction
- [ ] Task dependencies
- [ ] Priority levels
- [ ] Cancellation support

**Deliverables:**
```cpp
enum class TaskPriority {
    Low,
    Normal,
    High,
    Critical
};

class Task {
public:
    virtual ~Task() = default;
    virtual void Execute() = 0;
    virtual const char* GetName() const = 0;
};

// Lambda-based tasks
template<typename Func>
class LambdaTask : public Task {
public:
    LambdaTask(Func&& func, const char* name)
        : func_(std::forward<Func>(func)), name_(name) {}

    void Execute() override { func_(); }
    const char* GetName() const override { return name_; }

private:
    Func func_;
    const char* name_;
};
```

#### 3.2.2 Thread Pool
**Design Requirements:**
- [ ] Configurable thread count (default: hardware_concurrency - 1)
- [ ] Work-stealing queue for load balancing
- [ ] Graceful shutdown
- [ ] Thread affinity support (optional)

**Deliverables:**
```cpp
class ThreadPool {
public:
    explicit ThreadPool(size_t threadCount);
    ~ThreadPool();

    // Non-copyable, non-movable
    ThreadPool(const ThreadPool&) = delete;
    ThreadPool& operator=(const ThreadPool&) = delete;

    // Submit tasks
    template<typename Func>
    std::future<void> Submit(Func&& task, TaskPriority priority = TaskPriority::Normal);

    // Batch submission
    void SubmitBatch(std::vector<std::unique_ptr<Task>>& tasks);

    // Wait for completion
    void WaitIdle();

    // Statistics
    size_t GetThreadCount() const;
    size_t GetQueuedTaskCount() const;

    // Shutdown
    void Shutdown();

private:
    struct WorkerThread;
    std::vector<std::unique_ptr<WorkerThread>> workers_;
    std::atomic<bool> shutdown_;
};
```

### 3.3 Lock-Free Data Structures

#### 3.3.1 MPSC Queue (Multi-Producer Single-Consumer)
**Purpose:** Network packets to main thread

**Design Requirements:**
- [ ] Lock-free enqueue from worker threads
- [ ] Single-threaded dequeue from main thread
- [ ] Bounded size with overflow handling

**Deliverables:**
```cpp
template<typename T, size_t Capacity>
class MPSCQueue {
public:
    bool TryEnqueue(T&& item);
    bool TryDequeue(T& item);
    size_t Size() const;
    bool IsEmpty() const;

private:
    std::array<T, Capacity> buffer_;
    std::atomic<size_t> head_;
    std::atomic<size_t> tail_;
};
```

#### 3.3.2 SPMC Queue (Single-Producer Multi-Consumer)
**Purpose:** Main thread task distribution

**Design Requirements:**
- [ ] Lock-free dequeue from worker threads
- [ ] Single-threaded enqueue from main thread
- [ ] Work-stealing support

**Deliverables:**
```cpp
template<typename T, size_t Capacity>
class SPMCQueue {
public:
    bool TryEnqueue(T&& item);
    bool TryDequeue(T& item);
    bool TrySteal(T& item); // For work-stealing

private:
    std::array<T, Capacity> buffer_;
    std::atomic<size_t> head_;
    std::atomic<size_t> tail_;
};
```

### 3.4 Synchronization Primitives

#### 3.4.1 Spinlock
**Purpose:** Very short critical sections

**Deliverables:**
```cpp
class Spinlock {
public:
    void Lock();
    void Unlock();
    bool TryLock();

private:
    std::atomic_flag flag_ = ATOMIC_FLAG_INIT;
};
```

#### 3.4.2 Read-Write Lock
**Purpose:** Shared data with many readers, few writers

**Deliverables:**
```cpp
class RWLock {
public:
    void LockRead();
    void UnlockRead();
    void LockWrite();
    void UnlockWrite();

private:
    std::atomic<int32_t> readers_;
    std::atomic<bool> writer_;
};
```

### 3.5 Thread-Local Storage

#### 3.5.1 Per-Thread Allocators
**Design Requirements:**
- [ ] Thread-local frame allocators
- [ ] No synchronization needed
- [ ] Reset at frame boundaries

**Deliverables:**
```cpp
class ThreadLocalAllocator {
public:
    static void* Allocate(size_t size);
    static void Reset();

private:
    static thread_local StackAllocator allocator_;
};
```

### 3.6 Testing Requirements

- [ ] Thread pool stress tests (millions of tasks)
- [ ] Lock-free queue correctness tests
- [ ] Race condition detection (ThreadSanitizer)
- [ ] Deadlock detection
- [ ] Performance benchmarks (task overhead)

### 3.7 Documentation Deliverables

- [ ] Threading model architecture diagram
- [ ] Task submission guidelines
- [ ] Lock-free data structure usage guide
- [ ] Performance tuning guide
- [ ] Debugging multi-threaded issues guide

---

## Phase 4: Network Protocol Design

### Objectives
Design a robust UDP-based network protocol inspired by Quake III, handling packet loss, reordering, and providing reliability where needed.

### 4.1 Protocol Requirements

#### 4.1.1 Core Features
- [ ] **Connectionless:** UDP-based for low latency
- [ ] **Reliable Layer:** Optional reliability for critical messages
- [ ] **Ordered Delivery:** Sequence numbers for ordering
- [ ] **Fragmentation:** Support for large messages
- [ ] **Compression:** Reduce bandwidth usage
- [ ] **Delta Encoding:** Efficient state updates
- [ ] **Encryption:** Optional TLS/DTLS support

#### 4.1.2 Quality of Service
- [ ] **Latency Target:** <50ms for client input to server
- [ ] **Packet Loss Tolerance:** Graceful degradation up to 10% loss
- [ ] **Bandwidth Efficiency:** <5KB/s per client at 20Hz tick rate
- [ ] **Congestion Control:** Adaptive send rate

### 4.2 Packet Format

#### 4.2.1 Base Packet Structure
**Inspired by:** Quake III's packet format

**Design Requirements:**
```
+-------------------+
| Sequence (4 bytes)|  High bit set if fragment
+-------------------+
| Ack (4 bytes)     |  Last received sequence from peer
+-------------------+
| AckBits (4 bytes) |  Bitfield of acked packets (32 packets)
+-------------------+
| Payload Length    |  Variable-length encoded
+-------------------+
| Payload Type      |  Message type discriminator
+-------------------+
| Payload Data      |  Variable length
+-------------------+
| CRC32 (optional)  |  Packet integrity check
+-------------------+
```

**Deliverables:**
```cpp
struct PacketHeader {
    uint32_t sequence;      // Incremented for each packet sent
    uint32_t ack;           // Last sequence number received
    uint32_t ackBits;       // Bitfield of received packets [ack-32, ack-1]
    uint16_t payloadLength;
    uint8_t payloadType;
    uint8_t flags;          // Fragment, reliable, compressed, etc.

    static constexpr size_t SIZE = 16;
};

enum class PacketFlags : uint8_t {
    None = 0,
    Fragment = 1 << 0,
    Reliable = 1 << 1,
    Compressed = 1 << 2,
    Encrypted = 1 << 3
};
```

#### 4.2.2 Payload Types
**Design Requirements:**
- [ ] Define message types
- [ ] Each type has specific serialization

**Deliverables:**
```cpp
enum class PayloadType : uint8_t {
    // Connectionless (OOB)
    ConnectionRequest = 0,
    ConnectionChallenge = 1,
    ConnectionResponse = 2,
    ConnectionAccepted = 3,
    Disconnect = 4,

    // Game messages
    ClientInput = 10,
    ServerSnapshot = 11,
    ReliableCommand = 12,

    // System
    Ping = 20,
    Pong = 21,
    ServerInfo = 22,
};
```

### 4.3 Reliable Messaging

#### 4.3.1 Reliability Mechanism
**Inspired by:** Quake III's reliable command system

**Design Requirements:**
- [ ] Sliding window protocol
- [ ] Acknowledgment tracking
- [ ] Retransmission on timeout
- [ ] Duplicate detection

**Deliverables:**
```cpp
class ReliableChannel {
public:
    // Send reliable message
    bool SendReliable(const void* data, size_t length);

    // Process acknowledgment
    void OnAck(uint32_t sequence, uint32_t ackBits);

    // Retransmit unacked messages
    void UpdateRetransmissions(uint32_t currentTime);

    // Receive reliable message
    bool OnReliableMessage(uint32_t sequence, const void* data, size_t length);

private:
    struct ReliableMessage {
        uint32_t sequence;
        uint32_t sendTime;
        uint32_t retransmitTime;
        std::vector<uint8_t> data;
    };

    std::deque<ReliableMessage> sendQueue_;
    std::unordered_map<uint32_t, bool> receivedSequences_;
    uint32_t nextSendSequence_;
    uint32_t nextReceiveSequence_;
};
```

#### 4.3.2 Retransmission Strategy
**Design Requirements:**
- [ ] **Initial Timeout:** 200ms
- [ ] **Exponential Backoff:** 2x up to 2 seconds
- [ ] **Max Retries:** 5 attempts
- [ ] **Connection Drop:** After max retries exceeded

### 4.4 Packet Fragmentation

#### 4.4.1 Fragmentation Support
**Design Requirements:**
- [ ] Split large messages (>MTU) into fragments
- [ ] Reassembly buffer
- [ ] Fragment timeout and cleanup

**Deliverables:**
```cpp
class FragmentAssembler {
public:
    // Fragment a large message
    std::vector<Packet> FragmentMessage(const void* data, size_t length, size_t mtu);

    // Reassemble fragments
    bool OnFragment(uint32_t sequence, uint8_t fragmentIndex, uint8_t fragmentCount,
                    const void* data, size_t length);

    // Get assembled message
    bool TryGetAssembled(uint32_t sequence, std::vector<uint8_t>& out);

    // Cleanup old fragments
    void CleanupStaleFragments(uint32_t currentTime, uint32_t timeout);

private:
    struct FragmentGroup {
        uint32_t receiveTime;
        uint8_t fragmentCount;
        std::vector<bool> receivedMask;
        std::vector<std::vector<uint8_t>> fragments;
    };

    std::unordered_map<uint32_t, FragmentGroup> pendingFragments_;
};
```

### 4.5 Congestion Control

#### 4.5.1 Adaptive Send Rate
**Design Requirements:**
- [ ] Measure round-trip time (RTT)
- [ ] Detect packet loss
- [ ] Adjust send rate dynamically

**Deliverables:**
```cpp
class CongestionController {
public:
    // Update with packet acknowledgment
    void OnAck(uint32_t sequence, uint32_t sendTime, uint32_t ackTime);

    // Update with packet loss
    void OnPacketLoss(uint32_t sequence);

    // Get recommended send rate
    uint32_t GetSendRateBytesPerSecond() const;

    // Get RTT estimate
    float GetRTT() const;

private:
    float smoothedRTT_;
    float rttVariance_;
    uint32_t lossCount_;
    uint32_t sendRateLimit_;
};
```

### 4.6 Delta Encoding

#### 4.6.1 Delta Compression
**Inspired by:** Quake III's snapshot delta encoding

**Design Requirements:**
- [ ] Encode only changed fields
- [ ] Baseline states for new entities
- [ ] Bitfield for changed properties

**Deliverables:**
```cpp
class DeltaEncoder {
public:
    // Encode entity state delta
    void EncodeDelta(const EntityState* baseline, const EntityState* current,
                     BitWriter& writer);

    // Decode entity state delta
    bool DecodeDelta(const EntityState* baseline, EntityState* current,
                     BitReader& reader);

private:
    // Field-level delta encoding
    template<typename T>
    void EncodeField(const T& oldValue, const T& newValue, BitWriter& writer);
};
```

### 4.7 Testing Requirements

- [ ] Packet loss simulation (0%, 5%, 10%, 20%)
- [ ] Latency simulation (0ms, 50ms, 100ms, 200ms)
- [ ] Jitter simulation
- [ ] Packet reordering tests
- [ ] Fragmentation edge cases
- [ ] Reliable message delivery verification
- [ ] Bandwidth measurement tests

### 4.8 Documentation Deliverables

- [ ] Protocol specification document
- [ ] Packet format diagrams
- [ ] Reliability mechanism flow chart
- [ ] Delta encoding documentation
- [ ] Network simulation tool guide

---

## Phase 5: Network Handlers

### Objectives
Implement network I/O layer with efficient packet processing, connection management, and event dispatching.

### 5.1 Socket Layer

#### 5.1.1 Cross-Platform Socket Abstraction
**Design Requirements:**
- [ ] Abstract platform differences (BSD sockets, Winsock)
- [ ] Non-blocking I/O
- [ ] IPv4 and IPv6 support
- [ ] Dual-stack sockets (IPv6 with IPv4 fallback)

**Deliverables:**
```cpp
enum class AddressFamily {
    IPv4,
    IPv6
};

struct NetworkAddress {
    AddressFamily family;
    union {
        struct { uint8_t octets[4]; } ipv4;
        struct { uint8_t octets[16]; } ipv6;
    } address;
    uint16_t port;

    std::string ToString() const;
    static NetworkAddress FromString(const std::string& str);

    bool operator==(const NetworkAddress& other) const;
};

class Socket {
public:
    Socket(AddressFamily family, uint16_t port);
    ~Socket();

    // Non-copyable
    Socket(const Socket&) = delete;
    Socket& operator=(const Socket&) = delete;

    // Send/Receive
    ssize_t SendTo(const NetworkAddress& dest, const void* data, size_t length);
    ssize_t ReceiveFrom(NetworkAddress& source, void* buffer, size_t bufferSize);

    // Properties
    uint16_t GetPort() const;
    bool IsBlocking() const;
    void SetBlocking(bool blocking);

    // Statistics
    uint64_t GetBytesSent() const;
    uint64_t GetBytesReceived() const;

private:
    int socketFd_;
    uint16_t port_;
    AddressFamily family_;
    std::atomic<uint64_t> bytesSent_;
    std::atomic<uint64_t> bytesReceived_;
};
```

### 5.2 Connection Manager

#### 5.2.1 Connection State Machine
**Inspired by:** Quake III's connection flow

**Design Requirements:**
- [ ] Challenge-response handshake
- [ ] Timeout handling
- [ ] Connection state tracking
- [ ] Anti-DDoS measures

**State Machine:**
```
[Disconnected] -> [Challenging] -> [Connecting] -> [Connected] -> [Active]
      ^                                                              |
      |                                                              v
      +-------------------[Disconnecting]<--------------------------+
```

**Deliverables:**
```cpp
enum class ConnectionState {
    Disconnected,
    Challenging,    // Waiting for challenge response
    Connecting,     // Waiting for connection acceptance
    Connected,      // Connected but not in game
    Active,         // Fully in game
    Disconnecting   // Graceful disconnect
};

class Connection {
public:
    ConnectionState GetState() const;
    const NetworkAddress& GetAddress() const;
    uint32_t GetConnectionId() const;

    // Challenge system
    void SendChallenge();
    bool ValidateChallenge(uint32_t challenge);

    // Connection establishment
    void SendConnectRequest();
    void OnConnectAccepted();

    // Packet sending
    void SendPacket(const Packet& packet);
    void OnPacketReceived(const Packet& packet);

    // Timeout
    bool IsTimedOut(uint32_t currentTime) const;
    void UpdateLastReceiveTime(uint32_t currentTime);

private:
    ConnectionState state_;
    NetworkAddress address_;
    uint32_t connectionId_;
    uint32_t challenge_;
    uint32_t lastReceiveTime_;
    uint32_t lastSendTime_;

    ReliableChannel reliableChannel_;
    CongestionController congestionController_;
};

class ConnectionManager {
public:
    // Create new connection (server side)
    Connection* AcceptConnection(const NetworkAddress& address);

    // Initiate connection (client side)
    Connection* ConnectTo(const NetworkAddress& address);

    // Disconnect
    void DisconnectConnection(uint32_t connectionId, const char* reason);

    // Lookup
    Connection* GetConnection(uint32_t connectionId);
    Connection* GetConnectionByAddress(const NetworkAddress& address);

    // Update all connections
    void UpdateConnections(uint32_t currentTime);

private:
    std::unordered_map<uint32_t, std::unique_ptr<Connection>> connections_;
    std::unordered_map<NetworkAddress, uint32_t> addressToId_;
    uint32_t nextConnectionId_;
};
```

### 5.3 Packet Processing Pipeline

#### 5.3.1 Receive Path
**Design Requirements:**
- [ ] Non-blocking socket receive
- [ ] Packet validation (CRC, size)
- [ ] Deserialization
- [ ] Event dispatch

**Deliverables:**
```cpp
class PacketProcessor {
public:
    // Process received raw data
    void OnRawPacketReceived(const NetworkAddress& source, const uint8_t* data, size_t length);

    // Validation
    bool ValidatePacket(const uint8_t* data, size_t length);

    // Deserialization
    bool DeserializePacket(const uint8_t* data, size_t length, Packet& out);

    // Dispatch to handlers
    void DispatchPacket(Connection* connection, const Packet& packet);

private:
    std::unordered_map<PayloadType, PacketHandler*> handlers_;
};

class PacketHandler {
public:
    virtual ~PacketHandler() = default;
    virtual void HandlePacket(Connection* connection, const Packet& packet) = 0;
};

// Example handler
class ClientInputHandler : public PacketHandler {
public:
    void HandlePacket(Connection* connection, const Packet& packet) override;
};
```

#### 5.3.2 Send Path
**Design Requirements:**
- [ ] Packet serialization
- [ ] Queuing for send
- [ ] Batch sending
- [ ] Rate limiting

**Deliverables:**
```cpp
class PacketSender {
public:
    // Queue packet for sending
    void QueuePacket(Connection* connection, const Packet& packet, bool reliable);

    // Flush all queued packets
    void FlushPackets();

    // Process send queue for a connection
    void ProcessSendQueue(Connection* connection, uint32_t currentTime);

private:
    struct QueuedPacket {
        uint32_t connectionId;
        Packet packet;
        bool reliable;
        uint32_t queuedTime;
    };

    std::deque<QueuedPacket> sendQueue_;
    Socket* socket_;
};
```

### 5.4 Event System

#### 5.4.1 Network Events
**Design Requirements:**
- [ ] Event-driven architecture
- [ ] Type-safe event dispatch
- [ ] Priority-based handling

**Deliverables:**
```cpp
enum class NetworkEventType {
    ConnectionEstablished,
    ConnectionLost,
    PacketReceived,
    PacketSent,
    Timeout,
    Error
};

struct NetworkEvent {
    NetworkEventType type;
    uint32_t connectionId;
    uint32_t timestamp;

    // Event-specific data
    union {
        struct { const char* errorMessage; } error;
        struct { const Packet* packet; } packetReceived;
    } data;
};

class NetworkEventQueue {
public:
    void Push(NetworkEvent&& event);
    bool TryPop(NetworkEvent& event);
    bool IsEmpty() const;
    void Clear();

private:
    MPSCQueue<NetworkEvent, 1024> queue_;
};

class NetworkEventDispatcher {
public:
    using EventHandler = std::function<void(const NetworkEvent&)>;

    void RegisterHandler(NetworkEventType type, EventHandler handler);
    void UnregisterHandler(NetworkEventType type);
    void DispatchEvent(const NetworkEvent& event);

private:
    std::unordered_map<NetworkEventType, std::vector<EventHandler>> handlers_;
};
```

### 5.5 Network Thread

#### 5.5.1 I/O Thread
**Design Requirements:**
- [ ] Dedicated network I/O thread
- [ ] Event loop (select/poll/epoll/IOCP)
- [ ] Queue communication with main thread

**Deliverables:**
```cpp
class NetworkThread {
public:
    NetworkThread(Socket* socket, NetworkEventQueue* eventQueue);
    ~NetworkThread();

    // Start/Stop
    void Start();
    void Stop();

    // Queue packets for sending
    void QueueSend(const NetworkAddress& dest, const Packet& packet);

private:
    // Main loop
    void Run();

    // I/O
    void ProcessReceive();
    void ProcessSend();

    std::thread thread_;
    std::atomic<bool> running_;
    Socket* socket_;
    NetworkEventQueue* eventQueue_;
    MPSCQueue<QueuedPacket, 1024> sendQueue_;
};
```

### 5.6 Testing Requirements

- [ ] Connection establishment tests
- [ ] Timeout and reconnection tests
- [ ] Packet loss handling
- [ ] Multi-client stress tests (1000+ connections)
- [ ] Graceful shutdown tests
- [ ] IPv4/IPv6 compatibility tests

### 5.7 Documentation Deliverables

- [ ] Network architecture diagram
- [ ] Connection flow documentation
- [ ] Packet processing pipeline diagram
- [ ] Event system usage guide
- [ ] Performance tuning guide

---

## Phase 6: Network Protocol Serializer

### Objectives
Implement efficient, type-safe serialization/deserialization for network messages with minimal overhead.

### 6.1 Serialization Strategy

#### 6.1.1 Design Principles
- [ ] **Zero-Copy:** Minimize data copying
- [ ] **Type-Safe:** Compile-time type checking
- [ ] **Compact:** Minimize wire format size
- [ ] **Fast:** Minimal CPU overhead
- [ ] **Versioned:** Support protocol evolution

#### 6.1.2 Approach Selection
**Options:**
- **A. Manual bit-packing** (like Quake III)
- **B. Protocol Buffers / FlatBuffers**
- **C. Custom binary format with schema**
- **D. Hybrid (manual for hot path, schema for meta)**

**Recommended:** Option D (Hybrid)

### 6.2 Bit-Level Serialization

#### 6.2.1 BitWriter
**Design Requirements:**
- [ ] Write individual bits
- [ ] Write integers with custom bit width
- [ ] Write floats with quantization
- [ ] Buffer management

**Deliverables:**
```cpp
class BitWriter {
public:
    BitWriter(uint8_t* buffer, size_t bufferSize);

    // Write operations
    void WriteBits(uint32_t value, uint8_t numBits);
    void WriteByte(uint8_t value);
    void WriteShort(uint16_t value);
    void WriteInt(uint32_t value);
    void WriteLong(uint64_t value);
    void WriteFloat(float value);
    void WriteString(const char* str, size_t maxLength);

    // Quantized writes
    void WriteAngle8(float angle);   // 0-360 in 8 bits
    void WriteAngle16(float angle);  // 0-360 in 16 bits
    void WriteCoord(float coord);    // World coordinate
    void WriteVelocity(float vel);   // Velocity with reduced precision

    // State
    size_t GetBytesWritten() const;
    size_t GetBitsWritten() const;
    bool HasOverflowed() const;

    // Finalize
    void Flush();

private:
    uint8_t* buffer_;
    size_t bufferSize_;
    size_t byteOffset_;
    uint8_t bitOffset_;
    bool overflowed_;
};
```

#### 6.2.2 BitReader
**Design Requirements:**
- [ ] Read individual bits
- [ ] Read integers with custom bit width
- [ ] Read quantized floats
- [ ] Error detection

**Deliverables:**
```cpp
class BitReader {
public:
    BitReader(const uint8_t* buffer, size_t bufferSize);

    // Read operations
    uint32_t ReadBits(uint8_t numBits);
    uint8_t ReadByte();
    uint16_t ReadShort();
    uint32_t ReadInt();
    uint64_t ReadLong();
    float ReadFloat();
    const char* ReadString(char* buffer, size_t bufferSize);

    // Quantized reads
    float ReadAngle8();
    float ReadAngle16();
    float ReadCoord();
    float ReadVelocity();

    // State
    size_t GetBytesRead() const;
    size_t GetBitsRead() const;
    bool HasOverflowed() const;
    bool HasError() const;

private:
    const uint8_t* buffer_;
    size_t bufferSize_;
    size_t byteOffset_;
    uint8_t bitOffset_;
    bool error_;
};
```

### 6.3 Message Serialization

#### 6.3.1 Message Interface
**Design Requirements:**
- [ ] Polymorphic message base class
- [ ] Type identification
- [ ] Serialize/deserialize methods

**Deliverables:**
```cpp
class Message {
public:
    virtual ~Message() = default;
    virtual PayloadType GetType() const = 0;
    virtual bool Serialize(BitWriter& writer) const = 0;
    virtual bool Deserialize(BitReader& reader) = 0;
    virtual size_t GetEstimatedSize() const = 0;
};

// Example: Client Input Message
class ClientInputMessage : public Message {
public:
    uint32_t sequenceNumber;
    uint32_t serverTime;
    float forwardMove;
    float rightMove;
    float upMove;
    uint16_t buttons;
    float viewAngles[3];

    PayloadType GetType() const override { return PayloadType::ClientInput; }

    bool Serialize(BitWriter& writer) const override {
        writer.WriteInt(sequenceNumber);
        writer.WriteInt(serverTime);
        writer.WriteFloat(forwardMove);
        writer.WriteFloat(rightMove);
        writer.WriteFloat(upMove);
        writer.WriteShort(buttons);
        writer.WriteAngle16(viewAngles[0]);
        writer.WriteAngle16(viewAngles[1]);
        writer.WriteAngle16(viewAngles[2]);
        return !writer.HasOverflowed();
    }

    bool Deserialize(BitReader& reader) override {
        sequenceNumber = reader.ReadInt();
        serverTime = reader.ReadInt();
        forwardMove = reader.ReadFloat();
        rightMove = reader.ReadFloat();
        upMove = reader.ReadFloat();
        buttons = reader.ReadShort();
        viewAngles[0] = reader.ReadAngle16();
        viewAngles[1] = reader.ReadAngle16();
        viewAngles[2] = reader.ReadAngle16();
        return !reader.HasError();
    }

    size_t GetEstimatedSize() const override {
        return 4 + 4 + 4 + 4 + 4 + 2 + 2 + 2 + 2; // ~30 bytes
    }
};
```

#### 6.3.2 Message Factory
**Design Requirements:**
- [ ] Create messages by type
- [ ] Object pooling for frequent messages
- [ ] Registration system

**Deliverables:**
```cpp
class MessageFactory {
public:
    using CreateFunc = std::function<std::unique_ptr<Message>()>;

    // Register message type
    void RegisterMessage(PayloadType type, CreateFunc createFunc);

    // Create message
    std::unique_ptr<Message> CreateMessage(PayloadType type);

    // Pooled creation (reuses objects)
    Message* AcquireMessage(PayloadType type);
    void ReleaseMessage(Message* message);

private:
    std::unordered_map<PayloadType, CreateFunc> creators_;
    std::unordered_map<PayloadType, std::vector<Message*>> pools_;
};
```

### 6.4 Delta Serialization

#### 6.4.1 Entity State Delta
**Inspired by:** Quake III's MSG_WriteDeltaEntity

**Design Requirements:**
- [ ] Bitfield for changed fields
- [ ] Skip unchanged data
- [ ] Baseline compression

**Deliverables:**
```cpp
class EntityStateDeltaSerializer {
public:
    // Serialize delta
    static bool SerializeDelta(const EntityState* baseline, const EntityState* current,
                               BitWriter& writer);

    // Deserialize delta
    static bool DeserializeDelta(const EntityState* baseline, EntityState* current,
                                 BitReader& reader);

private:
    enum class EntityField : uint32_t {
        Position = 1 << 0,
        Rotation = 1 << 1,
        Velocity = 1 << 2,
        Type = 1 << 3,
        Flags = 1 << 4,
        Health = 1 << 5,
        // ... more fields
    };

    static uint32_t ComputeChangeMask(const EntityState* baseline, const EntityState* current);
    static void SerializeField(EntityField field, const EntityState* state, BitWriter& writer);
    static void DeserializeField(EntityField field, EntityState* state, BitReader& reader);
};
```

#### 6.4.2 Snapshot Serialization
**Design Requirements:**
- [ ] Player state delta
- [ ] Entity list delta
- [ ] Area visibility bits

**Deliverables:**
```cpp
struct Snapshot {
    uint32_t sequenceNumber;
    uint32_t serverTime;
    PlayerState playerState;
    std::vector<EntityState> entities;
    std::vector<uint8_t> areaBits;
};

class SnapshotSerializer {
public:
    // Serialize full snapshot
    static bool SerializeFull(const Snapshot& snapshot, BitWriter& writer);

    // Serialize delta snapshot
    static bool SerializeDelta(const Snapshot* baseline, const Snapshot& current,
                               BitWriter& writer);

    // Deserialize
    static bool DeserializeFull(Snapshot& snapshot, BitReader& reader);
    static bool DeserializeDelta(const Snapshot* baseline, Snapshot& current,
                                 BitReader& reader);

private:
    static void SerializePlayerState(const PlayerState& ps, BitWriter& writer);
    static void SerializeEntityList(const std::vector<EntityState>& entities, BitWriter& writer);
};
```

### 6.5 Compression

#### 6.5.1 Huffman Encoding
**Inspired by:** Quake III's MSG_Huffman

**Design Requirements:**
- [ ] Pre-computed Huffman tree
- [ ] Encode/decode bytes
- [ ] Statistics collection

**Deliverables:**
```cpp
class HuffmanCodec {
public:
    HuffmanCodec();

    // Encode buffer
    size_t Encode(const uint8_t* input, size_t inputSize,
                  uint8_t* output, size_t outputSize);

    // Decode buffer
    size_t Decode(const uint8_t* input, size_t inputSize,
                  uint8_t* output, size_t outputSize);

    // Build tree from statistics
    void BuildTree(const uint32_t frequencies[256]);

private:
    struct Node {
        uint16_t symbol;
        uint32_t frequency;
        Node* left;
        Node* right;
    };

    Node* root_;
    uint16_t encodingTable_[256]; // Symbol -> code
    uint8_t codeLengths_[256];    // Symbol -> bit length
};
```

#### 6.5.2 LZ4 Compression (Optional)
**Design Requirements:**
- [ ] Fast compression for large messages
- [ ] Integration with existing LZ4 library

### 6.6 Schema Evolution

#### 6.6.1 Versioning
**Design Requirements:**
- [ ] Protocol version in handshake
- [ ] Backward compatibility support
- [ ] Version negotiation

**Deliverables:**
```cpp
struct ProtocolVersion {
    uint16_t major;
    uint16_t minor;

    bool IsCompatibleWith(const ProtocolVersion& other) const {
        return major == other.major && minor >= other.minor;
    }
};

class ProtocolNegotiator {
public:
    static constexpr ProtocolVersion CURRENT_VERSION = {1, 0};

    bool NegotiateVersion(const ProtocolVersion& clientVersion,
                          ProtocolVersion& negotiatedVersion);
};
```

### 6.7 Testing Requirements

- [ ] Round-trip serialization tests (serialize -> deserialize -> compare)
- [ ] Delta encoding correctness tests
- [ ] Bit-packing edge cases (0 bits, 32 bits, overflow)
- [ ] Compression ratio measurements
- [ ] Performance benchmarks (serialize/deserialize throughput)
- [ ] Backward compatibility tests

### 6.8 Documentation Deliverables

- [ ] Serialization format specification
- [ ] Delta encoding algorithm documentation
- [ ] Bit-packing conventions
- [ ] Message schema documentation
- [ ] Compression usage guide

---

## Phase 7: Quake III-Inspired Features

### Objectives
Implement additional features inspired by Quake III Arena that enhance server functionality and robustness.

### 7.1 Challenge-Response System

#### 7.1.1 Anti-Spoofing
**Inspired by:** Quake III's SV_GetChallenge

**Design Requirements:**
- [ ] Random challenge generation
- [ ] Challenge expiration (5 seconds)
- [ ] IP address validation
- [ ] Challenge table with limited size

**Deliverables:**
```cpp
struct Challenge {
    NetworkAddress address;
    uint32_t challengeNumber;
    uint32_t issueTime;
    bool connected;
};

class ChallengeManager {
public:
    static constexpr size_t MAX_CHALLENGES = 1024;
    static constexpr uint32_t CHALLENGE_TIMEOUT_MS = 5000;

    // Issue new challenge
    uint32_t IssueChallenge(const NetworkAddress& address);

    // Validate challenge
    bool ValidateChallenge(const NetworkAddress& address, uint32_t challengeNumber);

    // Mark challenge as used
    void MarkChallengeConnected(const NetworkAddress& address, uint32_t challengeNumber);

    // Cleanup expired challenges
    void CleanupExpiredChallenges(uint32_t currentTime);

private:
    std::array<Challenge, MAX_CHALLENGES> challenges_;
    size_t nextChallengeIndex_;
};
```

### 7.2 Master Server Integration

#### 7.2.1 Heartbeat System
**Inspired by:** Quake III's SV_MasterHeartbeat

**Design Requirements:**
- [ ] Periodic heartbeat (every 5 minutes)
- [ ] Server info advertisement
- [ ] Multiple master server support
- [ ] Graceful shutdown notification

**Deliverables:**
```cpp
struct ServerInfo {
    std::string hostname;
    std::string mapName;
    uint32_t currentPlayers;
    uint32_t maxPlayers;
    uint32_t gameType;
    std::string version;
    std::vector<std::string> tags;
};

class MasterServerClient {
public:
    static constexpr uint32_t HEARTBEAT_INTERVAL_MS = 300000; // 5 minutes

    // Register with master server
    void RegisterServer(const NetworkAddress& masterAddr, const ServerInfo& info);

    // Send heartbeat
    void SendHeartbeat(uint32_t currentTime);

    // Notify shutdown
    void NotifyShutdown();

    // Update server info
    void UpdateServerInfo(const ServerInfo& info);

private:
    std::vector<NetworkAddress> masterServers_;
    ServerInfo serverInfo_;
    uint32_t lastHeartbeatTime_;
};
```

### 7.3 Console Variable System

#### 7.3.1 Cvar System
**Inspired by:** Quake III's cvar system

**Design Requirements:**
- [ ] String, integer, float types
- [ ] Flags (SERVERINFO, READONLY, ARCHIVE, etc.)
- [ ] Change callbacks
- [ ] Persistence (save/load)

**Deliverables:**
```cpp
enum class CvarFlags : uint32_t {
    None = 0,
    Archive = 1 << 0,      // Save to config file
    ServerInfo = 1 << 1,   // Sent to clients
    ReadOnly = 1 << 2,     // Cannot be changed
    Latch = 1 << 3,        // Requires restart to apply
    Cheat = 1 << 4         // Only works with cheats enabled
};

class Cvar {
public:
    const char* GetName() const;
    const char* GetString() const;
    int GetInt() const;
    float GetFloat() const;

    void SetString(const char* value);
    void SetInt(int value);
    void SetFloat(float value);

    CvarFlags GetFlags() const;
    bool HasFlag(CvarFlags flag) const;

private:
    std::string name_;
    std::string value_;
    std::string defaultValue_;
    CvarFlags flags_;
};

class CvarManager {
public:
    // Register cvar
    Cvar* Register(const char* name, const char* defaultValue, CvarFlags flags);

    // Get cvar
    Cvar* Get(const char* name);

    // Set cvar
    void Set(const char* name, const char* value);

    // List cvars
    void ListCvars(const char* filter = nullptr);

    // Save/Load
    void SaveToFile(const char* filename);
    void LoadFromFile(const char* filename);

    // Get info string (for SERVERINFO cvars)
    std::string GetInfoString(CvarFlags filter);

private:
    std::unordered_map<std::string, std::unique_ptr<Cvar>> cvars_;
};
```

### 7.4 Command System

#### 7.4.1 Console Commands
**Inspired by:** Quake III's command system

**Design Requirements:**
- [ ] Command registration
- [ ] Argument parsing
- [ ] Auto-completion
- [ ] Help text

**Deliverables:**
```cpp
class Command {
public:
    using CommandFunc = std::function<void(const std::vector<std::string>&)>;

    Command(const char* name, CommandFunc func, const char* help);

    const char* GetName() const;
    const char* GetHelp() const;
    void Execute(const std::vector<std::string>& args);

private:
    std::string name_;
    CommandFunc func_;
    std::string help_;
};

class CommandManager {
public:
    // Register command
    void RegisterCommand(const char* name, Command::CommandFunc func, const char* help);

    // Execute command
    void Execute(const char* commandLine);

    // Auto-complete
    std::vector<std::string> AutoComplete(const char* partial);

    // List commands
    void ListCommands(const char* filter = nullptr);

private:
    std::unordered_map<std::string, std::unique_ptr<Command>> commands_;
};
```

### 7.5 Bot Support

#### 7.5.1 Bot Client Slots
**Inspired by:** Quake III's bot system

**Design Requirements:**
- [ ] Bots occupy client slots
- [ ] Loopback network address (NA_BOT)
- [ ] Synchronous input processing
- [ ] Bot management commands

**Deliverables:**
```cpp
class BotClient : public Client {
public:
    BotClient(uint32_t clientId, const char* name);

    // Override network methods
    void SendPacket(const Packet& packet) override;
    void OnPacketReceived(const Packet& packet) override;

    // Bot AI interface
    void Think(uint32_t deltaTime);
    void SetInput(const PlayerInput& input);

private:
    PlayerInput currentInput_;
};

class BotManager {
public:
    // Add bot
    BotClient* AddBot(const char* name, uint32_t skill);

    // Remove bot
    void RemoveBot(uint32_t clientId);

    // Update all bots
    void UpdateBots(uint32_t deltaTime);

    // Fill server with bots
    void FillWithBots(uint32_t targetPlayerCount);

private:
    std::vector<BotClient*> bots_;
};
```

### 7.6 Server Browser Protocol

#### 7.6.1 Query Handling
**Inspired by:** Quake III's getinfo/getstatus

**Design Requirements:**
- [ ] Handle "getinfo" queries
- [ ] Handle "getstatus" queries
- [ ] Return server info quickly
- [ ] Rate limiting

**Deliverables:**
```cpp
class ServerBrowserHandler {
public:
    // Handle info query (minimal response)
    void OnGetInfo(const NetworkAddress& source);

    // Handle status query (full response)
    void OnGetStatus(const NetworkAddress& source);

    // Rate limiting
    bool ShouldRateLimit(const NetworkAddress& source);

private:
    struct QueryInfo {
        NetworkAddress address;
        uint32_t lastQueryTime;
        uint32_t queryCount;
    };

    std::unordered_map<NetworkAddress, QueryInfo> recentQueries_;
};
```

### 7.7 Pure Server Mode

#### 7.7.1 File Integrity Checking
**Inspired by:** Quake III's sv_pure system

**Design Requirements:**
- [ ] Compute file checksums (CRC32/MD5)
- [ ] Client file validation
- [ ] Referenced file list
- [ ] Kick on mismatch

**Deliverables:**
```cpp
struct FileChecksum {
    std::string filename;
    uint32_t crc32;
    std::string md5;
};

class PureServerValidator {
public:
    // Compute checksums for all game files
    void BuildFileList(const char* gameDir);

    // Get checksum string for clients
    std::string GetChecksumString() const;

    // Validate client checksums
    bool ValidateClient(const std::string& clientChecksums);

    // Get list of required files
    std::vector<std::string> GetRequiredFiles() const;

private:
    std::vector<FileChecksum> fileList_;
};
```

### 7.8 Rate Limiting and Flood Protection

#### 7.8.1 Client Rate Limiting
**Inspired by:** Quake III's sv_floodProtect

**Design Requirements:**
- [ ] Command rate limiting
- [ ] Chat flood protection
- [ ] Connection attempt limiting
- [ ] Progressive penalties

**Deliverables:**
```cpp
class FloodProtection {
public:
    // Check if action is allowed
    bool CheckCommand(uint32_t clientId, const char* command);
    bool CheckChat(uint32_t clientId, const char* message);
    bool CheckConnection(const NetworkAddress& address);

    // Update (decay counters)
    void Update(uint32_t currentTime);

private:
    struct RateLimiter {
        uint32_t count;
        uint32_t lastTime;
        uint32_t penalty;
    };

    std::unordered_map<uint32_t, RateLimiter> commandLimiters_;
    std::unordered_map<uint32_t, RateLimiter> chatLimiters_;
    std::unordered_map<NetworkAddress, RateLimiter> connectionLimiters_;
};
```

### 7.9 Spatial Partitioning

#### 7.9.1 Sector-Based World
**Inspired by:** Quake III's sv_world.c

**Design Requirements:**
- [ ] BSP-like spatial partitioning
- [ ] Entity linking/unlinking
- [ ] Area queries
- [ ] Visibility determination

**Deliverables:**
```cpp
struct WorldSector {
    int axis;              // -1 for leaf
    float distance;
    WorldSector* children[2];
    Entity* entities;      // Linked list
};

class SpatialPartitioning {
public:
    // Initialize world
    void InitWorld(const AABB& worldBounds);

    // Link/unlink entities
    void LinkEntity(Entity* entity);
    void UnlinkEntity(Entity* entity);

    // Queries
    void GetEntitiesInBounds(const AABB& bounds, std::vector<Entity*>& out);
    void GetEntitiesInRadius(const Vector3& center, float radius, std::vector<Entity*>& out);

    // Trace
    bool TraceLine(const Vector3& start, const Vector3& end, TraceResult& result);

private:
    WorldSector* BuildSectorTree(const AABB& bounds, int depth);
    void LinkEntityToSector(Entity* entity, WorldSector* sector);

    WorldSector* root_;
    AABB worldBounds_;
};
```

### 7.10 Testing Requirements

- [ ] Challenge-response security tests
- [ ] Master server communication tests
- [ ] Cvar persistence tests
- [ ] Command parsing tests
- [ ] Bot AI basic functionality
- [ ] Server browser queries
- [ ] File checksum validation
- [ ] Flood protection effectiveness
- [ ] Spatial query correctness

### 7.11 Documentation Deliverables

- [ ] Challenge-response protocol documentation
- [ ] Master server API specification
- [ ] Cvar system usage guide
- [ ] Command system API reference
- [ ] Bot integration guide
- [ ] Pure server configuration guide
- [ ] Spatial partitioning algorithm documentation

---

## Quality Assurance

### Testing Strategy

#### Unit Tests
- **Coverage Target:** >80%
- **Framework:** Google Test or Catch2
- **Focus Areas:**
  - Memory allocators
  - Object pools
  - Serialization
  - Network protocol
  - Data structures

#### Integration Tests
- **Server startup/shutdown**
- **Client connection flow**
- **Packet send/receive**
- **Multi-threaded coordination**

#### Stress Tests
- **1000+ concurrent connections**
- **Millions of allocations/deallocations**
- **High packet loss scenarios**
- **CPU and memory limits**

#### Performance Tests
- **Benchmarks for hot paths**
  - Serialization: >1M messages/sec
  - Memory allocation: <100ns per allocation
  - Packet processing: <10μs per packet
- **Profiling with perf/VTune**
- **Memory profiling with Valgrind/Heaptrack**

### Code Review Process

- [ ] All code reviewed by at least one other engineer
- [ ] Static analysis (clang-tidy, cppcheck)
- [ ] Sanitizers (ASan, UBSan, TSan)
- [ ] Coding standards compliance

### Continuous Integration

- [ ] Automated build on commit
- [ ] Run all tests
- [ ] Code coverage reports
- [ ] Performance regression detection

---

## Documentation Requirements

### Technical Documentation

1. **Architecture Document**
   - System overview
   - Component diagrams
   - Data flow diagrams

2. **API Reference**
   - Doxygen-generated documentation
   - Usage examples
   - Best practices

3. **Developer Guide**
   - Setup instructions
   - Building and running
   - Debugging tips

4. **Protocol Specification**
   - Packet formats
   - Message schemas
   - State machines

### Operational Documentation

1. **Deployment Guide**
   - System requirements
   - Configuration options
   - Monitoring and logging

2. **Troubleshooting Guide**
   - Common issues
   - Diagnostic tools
   - Performance tuning

---

## Success Criteria

### Phase Completion Criteria

Each phase is complete when:
- [ ] All design deliverables documented
- [ ] API interfaces defined and reviewed
- [ ] Test plan created
- [ ] Documentation written
- [ ] Peer review approved

### Project Success Metrics

- [ ] **Performance:** Supports 100+ clients at 20Hz tick rate
- [ ] **Reliability:** <0.01% packet loss in normal conditions
- [ ] **Memory:** <150KB per client
- [ ] **Latency:** <50ms server processing time
- [ ] **Scalability:** Linear performance scaling up to core count
- [ ] **Code Quality:** >80% test coverage, zero critical bugs

---

## Project Timeline

### Estimated Duration

**Total:** 12-16 weeks (planning phase only)

- **Phase 1 (Memory Model):** 2 weeks
- **Phase 2 (Object Pools):** 2 weeks
- **Phase 3 (Threading):** 2 weeks
- **Phase 4 (Protocol):** 2 weeks
- **Phase 5 (Handlers):** 2 weeks
- **Phase 6 (Serializer):** 2 weeks
- **Phase 7 (Features):** 2-3 weeks
- **Integration & Testing:** 2-3 weeks

---

## Risk Management

### Technical Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Lock-free algorithms complexity | High | Use proven algorithms, extensive testing |
| Cross-platform compatibility | Medium | Abstract platform APIs early |
| Performance targets not met | High | Benchmark early and often |
| Network protocol issues | High | Extensive network simulation testing |

### Schedule Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Scope creep | Medium | Strict phase boundaries, change control |
| Underestimated complexity | Medium | Buffer time in schedule |
| Dependencies on external libraries | Low | Identify alternatives early |

---

## Appendices

### A. Glossary

- **Tick Rate:** Server simulation frequency (Hz)
- **Snapshot:** Complete game state at a point in time
- **Delta Compression:** Sending only changed data
- **MTU:** Maximum Transmission Unit (typical: 1500 bytes)
- **RTT:** Round-Trip Time (network latency)
- **PVS:** Potentially Visible Set (visibility culling)

### B. References

- Quake III Arena Source Code (id Software)
- "Networking for Game Programmers" by Glenn Fiedler
- "Data-Oriented Design" by Richard Fabian
- "Game Engine Architecture" by Jason Gregory
- "Real-Time Collision Detection" by Christer Ericson

### C. Tools and Libraries

**Recommended:**
- Build System: CMake
- Testing: Google Test
- Profiling: perf, VTune, Tracy
- Sanitizers: ASan, UBSan, TSan
- Documentation: Doxygen
- Version Control: Git

---

**Document Control**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01-23 | Development Team | Initial SOP creation |

**Approval:**

- [ ] Technical Lead: _________________ Date: _______
- [ ] Project Manager: _________________ Date: _______
- [ ] QA Lead: _________________ Date: _______

---

**End of Standard Operating Procedure**
