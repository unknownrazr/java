# CyberShield – Java Cybersecurity Simulator

A local cybersecurity showcase application built for a **3rd-semester engineering Java** course using **Core Java only** (`com.sun.net.httpserver.HttpServer`) and a single **`index.html`** frontend (HTML + CSS + JavaScript). No Spring Boot, Node.js, Python, database, or external libraries are used.

All security checks, watchlists, IP blocks, and attack simulations run **locally** in memory and flat text files. No real network scanning or external traffic is generated.

---

## Table of Contents

1. [Project Structure](#1-project-structure)
2. [How to Compile and Run](#2-how-to-compile-and-run)
3. [Explanation of Every File](#3-explanation-of-every-file)
4. [Step-by-Step Processes (How Everything Works)](#4-step-by-step-processes-how-everything-works)
5. [API Endpoints](#5-api-endpoints)
6. [Demo Accounts & Simulated Watchlist IPs](#6-demo-accounts--simulated-watchlist-ips)
7. [OOPS & Java Concepts (Viva Quick Guide)](#7-oops--java-concepts-viva-quick-guide)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Project Structure

```text
CyberShield/
├── index.html                      # Single-file frontend (HTML, CSS, JavaScript)
├── README.md                       # Complete guide to all files and processes
├── data/
│   ├── security_logs.txt           # Persistent security event log file
│   └── users.txt                   # Persistent user accounts & registration IPs
├── src/                            # Human-readable Java source code (13 files)
│   ├── Main.java                   # Entry point
│   ├── WebServer.java              # Built-in Java HttpServer & API routes
│   ├── LoginService.java           # Auth, lockout, registration limit, IP blocklist
│   ├── AttackSimulator.java        # Multithreaded attack simulations
│   ├── User.java                   # User account model
│   ├── SecurityEvent.java          # Security log event model & static counter
│   ├── SecurityModule.java         # Common interface for core modules
│   ├── ThreatDetector.java         # Abstract base class for threat detectors
│   ├── BruteForceDetector.java     # Repeated failed login detector
│   ├── SuspiciousIPDetector.java   # Watchlist, blocked & high-failure IP detector
│   ├── DetectorFactory.java        # Factory Pattern for creating detectors
│   ├── SecurityLogManager.java     # Singleton log manager with file I/O
│   └── InvalidInputException.java  # Custom checked exception for bad inputs
└── out/                            # Compiled Java bytecode (.class files, auto-generated)
    └── *.class                     # 13 compiled files executed by the JVM
```

---

## 2. How to Compile and Run

Open a terminal inside the project root folder (`z:\JAVA cybershield`).

### Windows (PowerShell)

```powershell
# 1. Create output folder (if missing) and compile all .java files into out/
mkdir out -Force
javac -d out src\*.java

# 2. Run the compiled program on the JVM
java -cp out Main
```

### Linux / macOS

```bash
mkdir -p out
javac -d out src/*.java
java -cp out Main
```

Then open your browser at:

```text
http://localhost:8080
```

> **Note:** To use a different port (if `8080` is busy):
> ```powershell
> java -cp out Main 8081
> ```
> Press **`Ctrl + C`** in the terminal to stop the server cleanly.

---

## 3. Explanation of Every File

### Frontend & Documentation

| File | Purpose & Process |
|------|-------------------|
| `index.html` | Single-file web UI containing all HTML, CSS, and JavaScript. Connects to the Java backend via `fetch()` calls (`/api/state`, `/api/login`, `/api/register`, `/api/ip/*`, `/api/simulate/*`, etc.). Escapes dynamic output with `escapeHtml()` before rendering and never relies on frontend-only validation. |
| `README.md` | This documentation file covering project setup, every file, runtime processes, API routes, and viva concepts. |

### Persistent Data Files (`data/`)

| File | Format | Purpose |
|------|--------|---------|
| `data/security_logs.txt` | `ID \| Timestamp \| Severity \| EventType \| Username \| IP \| Message` | Stores every startup, shutdown, login, lockout, registration, threat alert, IP block/unblock, and simulation event. Automatically loaded on startup and appended in real time. |
| `data/users.txt` | `Username \| Password \| RegisteredIP` | Stores all registered user accounts along with the IPv4 address used at registration. Loaded on startup to restore accounts and rebuild IP registration counts. |

### Java Source Files (`src/` — 13 files)

1. **`Main.java`** — *Application Entry Point*
   - Parses an optional port number from `args[0]` (default `8080`).
   - Calls `SecurityLogManager.getInstance()` to load previous logs from `data/security_logs.txt`.
   - Records a `SYSTEM_START` event.
   - Creates `LoginService` (which loads `data/users.txt` and builds threat detectors) and starts `WebServer`.
   - Registers a JVM shutdown hook to log `SYSTEM_STOP` and stop the HTTP server gracefully on `Ctrl + C`.

2. **`WebServer.java`** — *Local HTTP Server & Router*
   - Uses Java's built-in `com.sun.net.httpserver.HttpServer` bound to `127.0.0.1:<port>`.
   - Uses `Executors.newFixedThreadPool(4)` so concurrent browser requests are handled cleanly.
   - Serves `index.html` on `/` and `/index.html`.
   - Parses `application/x-www-form-urlencoded` POST bodies using `URLDecoder` (no external JSON library).
   - Routes all `/api/*` requests to `LoginService`, `AttackSimulator`, or `SecurityLogManager` and returns JSON or plain-text responses.

3. **`LoginService.java`** — *Core Security & Business Logic*
   - Implements `SecurityModule`.
   - Holds core `HashMap` collections:
     - `HashMap<String, User> users` — Fast lookup by username.
     - `HashMap<String, Integer> failedAttemptsByIp` — Tracks failed logins per IP.
     - `HashMap<String, Integer> registrationsByIp` — Tracks account registrations per IP (max **2**).
     - `HashMap<String, String> blockedIps` — Blocked IPv4 address mapped to its block reason.
   - Holds `ArrayList<String> userOrder` (preserves display order) and `ArrayList<ThreatDetector> detectors` (created via `DetectorFactory`).
   - Validates username, password (rejects `|` and newlines), and IPv4 format (`0–255` octets via `split("\\.")` and `Integer.parseInt()`), throwing `InvalidInputException` when invalid.
   - Enforces **3-consecutive-failure auto-lockout** for logins and **max-2-accounts-per-IP auto-block** for registrations.
   - Runs every `ThreatDetector` polymorphically on login attempts.
   - All state-changing and snapshot methods are `synchronized` for thread safety.

4. **`AttackSimulator.java`** — *Multithreaded Attack Simulator*
   - Implements `SecurityModule`.
   - Creates concurrent Java `Thread` objects (`start()` and `join()`) to simulate real attacks safely inside localhost:
     - `simulateBruteForce()` — **3 threads** attacking `student` with wrong passwords.
     - `simulateMassRegistration()` — **4 threads** attempting to register accounts from the same IP.
     - `simulateThreatWave()` — **3 threads** hitting watchlist, repeated-failure, and blocked-IP detection simultaneously.
     - `simulateConcurrentLogging()` — **5 threads** writing 2 events each (10 total) to `data/security_logs.txt`.
   - Collects per-thread results in a thread-safe `Collections.synchronizedList(...)` and returns a JSON summary.

5. **`User.java`** — *Encapsulated Account Model*
   - Private fields: `username`, `password`, `failedAttempts`, `locked`, `lastIp`, `registeredIp`.
   - Provides getters, setters, and helpers: `incrementFailedAttempts()`, `resetFailedAttempts()`, `unlockAccount()`.
   - Converts to/from flat-file format (`toRecordLine()` / `fromRecordLine()`).
   - Converts to JSON via `toJson()` (intentionally omits `password`).

6. **`SecurityEvent.java`** — *Encapsulated Event Model & Static Counter*
   - Declares `private static int totalEventCounter = 0` shared across all event instances.
   - Private fields: `eventId`, `timestamp`, `eventType`, `username`, `ipAddress`, `severity`, `message`.
   - Overloaded constructors: one for new events (auto-increments counter) and one for reloaded events (syncs counter).
   - Sanitizes delimiter characters (`|`, `\r`, `\n`), formats/parses log lines (`toLogLine()` / `fromLogLine()`), and provides `escapeJson()` for safe JSON output.

7. **`SecurityModule.java`** — *Core Interface*
   - Declares `getModuleName()`, `getModuleStatus()`, and `getDescription()`.
   - Implemented by `LoginService`, `ThreatDetector` (and subclasses), `SecurityLogManager`, and `AttackSimulator`.

8. **`ThreatDetector.java`** — *Abstract Parent Class*
   - `public abstract class ThreatDetector implements SecurityModule`.
   - Stores shared `detectorName`, `threshold`, and `description`.
   - Declares abstract methods `detect(...)` and `getRuleSummary()` that subclasses must override.

9. **`BruteForceDetector.java`** — *Behavior-Based Account Detector*
   - Extends `ThreatDetector` (default threshold = `3`).
   - Returns `MEDIUM` warning (`THREAT_REPEATED_FAIL`) at 2 consecutive failed attempts for a user.
   - Returns `HIGH` alert (`THREAT_BRUTE_FORCE`) at 3+ consecutive failed attempts.

10. **`SuspiciousIPDetector.java`** — *Reputation- & Behavior-Based IP Detector*
    - Extends `ThreatDetector` (default threshold = `3`).
    - Maintains a `HashMap<String, String> simulatedWatchlist` of RFC 5737 test IPs (no real scanning).
    - Flags:
      - Already blocked IPs → `HIGH` (`THREAT_BLOCKED_IP`).
      - Watchlisted IPs → `HIGH` (`THREAT_SUSPICIOUS_IP`) even with `0` failed attempts.
      - `>= 3` failed attempts from an IP → `HIGH` (`THREAT_SUSPICIOUS_IP`).
      - `2` failed attempts from an IP → `MEDIUM` (`THREAT_SUSPICIOUS_IP`).

11. **`DetectorFactory.java`** — *Factory Pattern*
    - Private constructor prevents instantiation.
    - Static method `createDetector(String detectorType)` returns `new BruteForceDetector()` for `"bruteforce"` or `new SuspiciousIPDetector()` for `"suspiciousip"`. Throws `IllegalArgumentException` for unknown types.

12. **`SecurityLogManager.java`** — *Singleton Log Manager & File I/O*
    - Implements `SecurityModule`.
    - Private static `instance`, private constructor, and `public static synchronized getInstance()`.
    - Maintains `ArrayList<SecurityEvent> events` in memory.
    - Loads previous logs on startup (`BufferedReader`/`FileReader`) and appends new events (`BufferedWriter`/`FileWriter`).
    - Provides `getRecentEvents()`, `getRecentThreatEvents()`, `readRawLogFile()`, and `clearLogs()`.

13. **`InvalidInputException.java`** — *Custom Checked Exception*
    - Extends `Exception`. Thrown by `LoginService` when username, password, or IPv4 input fails validation.

### Compiled Output (`out/*.class`)

- Generated automatically when you run `javac -d out src\*.java`.
- Contains binary **JVM bytecode** (not plain text), which is why opening a `.class` file directly shows unreadable control characters (`NUL`, `SOH`, etc.).
- **Never edit `.class` files** — always edit the matching `.java` file in `src/` and recompile.
- To inspect bytecode without extensions, run:
  ```powershell
  javap -c -p out\AttackSimulator.class
  ```

---

## 4. Step-by-Step Processes (How Everything Works)

### Process A: Application Startup

```text
Main.main()
  ├─► SecurityLogManager.getInstance()
  │     ├─► Ensures data/security_logs.txt exists
  │     └─► Reads previous lines via BufferedReader into ArrayList & syncs static event ID counter
  ├─► Logs SYSTEM_START event (appends to data/security_logs.txt)
  ├─► new LoginService()
  │     ├─► Loads accounts from data/users.txt (or seeds 4 demo accounts if empty)
  │     ├─► Rebuilds HashMap<String, Integer> registrationsByIp from loaded users
  │     ├─► Auto-blocks any IP already having > 2 accounts in data/users.txt
  │     └─► Calls DetectorFactory.createDetector(...) to build BruteForceDetector & SuspiciousIPDetector
  └─► WebServer.start()
        └─► Listens on http://127.0.0.1:8080 with a 4-thread pool
```

### Process B: Login Security & Auto-Lockout

1. User submits `username`, `password`, and `ip` from `index.html` → `POST /api/login`.
2. `LoginService.processLoginJson()` validates all 3 inputs (throws `InvalidInputException` if malformed).
3. Checks if `ip` is in `blockedIps`. If blocked: increments IP failure count, logs `LOGIN_DENIED_BLOCKED_IP`, runs detectors, denies access.
4. Looks up `username` in `HashMap<String, User> users`. If missing: increments IP failure count, logs `LOGIN_FAILED`, runs detectors, returns generic error.
5. Checks if `user.isLocked()`. If locked: increments IP failure count, logs `LOGIN_DENIED_LOCKED`, runs detectors, denies access.
6. Compares password:
   - **Match:** resets user's consecutive `failedAttempts` to `0`, logs `LOGIN_SUCCESS`, runs detectors (so watchlist IPs still raise an alert even on valid login).
   - **Mismatch:** increments user's `failedAttempts` and `failedAttemptsByIp`, logs `LOGIN_FAILED`, runs detectors (`BruteForceDetector` + `SuspiciousIPDetector`).
   - If `user.getFailedAttempts() >= 3`: sets `locked = true`, logs `ACCOUNT_LOCKED` (`HIGH`), and locks the account until manually unlocked.
7. Frontend calls `GET /api/state` and refreshes all tables and metrics.

### Process C: Account Registration & Max-2-Per-IP Auto-Block

1. User submits `username`, `password`, and `ip` from the registration form → `POST /api/register`.
2. Java backend (`LoginService.registerUserJson()`) validates username, password (no `|` or newlines), and IPv4 address.
3. Rejects if `username` already exists in `users` (`REGISTER_FAILED`).
4. Rejects if `ip` is already in `blockedIps` (`REGISTER_DENIED_BLOCKED_IP`).
5. Reads `currentCount = registrationsByIp.getOrDefault(ip, 0)`:
   - If `currentCount >= 2` (attempting a **3rd** account on the same IP):
     - Adds `ip` to `blockedIps` with an auto-block reason.
     - Logs `REGISTER_LIMIT_REACHED` (`HIGH`) and `IP_BLOCKED` (`HIGH`).
     - Returns an error telling the user the IP exceeded the limit of 2 accounts and was **automatically blocked**.
     - Future logins and registrations from that IP are denied until manually unblocked.
   - If `currentCount < 2`:
     - Appends `username | password | ip` to `data/users.txt`.
     - Adds the new `User` to `users` and `userOrder`.
     - Increments `registrationsByIp` (`1/2` or `2/2`).
     - Logs `ACCOUNT_REGISTERED` (`INFO`).
6. On server restart, `loadUsersFromFile()` reads `data/users.txt` and rebuilds `registrationsByIp`, preserving all counts (and auto-blocking any IP that already has `> 2` saved accounts).

### Process D: Threat Detection (Polymorphism)

Whenever a login attempt runs, `LoginService.runDetectors()` loops through `ArrayList<ThreatDetector>`:

```text
for (ThreatDetector detector : detectors) {
    SecurityEvent alert = detector.detect(username, ip, userFails, ipFails, isIpBlocked);
    if (alert != null) {
        logManager.addEvent(alert);
    }
}
```

- Same method call (`detector.detect(...)`) executes **different logic** depending on the subclass:
  - `BruteForceDetector` monitors consecutive failures per **user**.
  - `SuspiciousIPDetector` monitors **reputation** (simulated watchlist + blocklist) and **behavior** (repeated failures per IP).
- **Why watchlist IPs show `HIGH` risk with `0` failed attempts:** those 3 RFC 5737 test IPs represent known bad sources from threat intelligence, so they are flagged on reputation even before attempting a login.

### Process E: Security Logging & Persistence

1. Every security action calls `SecurityLogManager.getInstance().addEvent(event)`.
2. Because `addEvent()` is `synchronized`, only one thread writes at a time (no mixed/corrupted lines).
3. The event is added to the in-memory `ArrayList<SecurityEvent>` **and** appended immediately to `data/security_logs.txt` using `BufferedWriter`.
4. Clicking **View Raw security_logs.txt** fetches `GET /api/logs/raw` directly from disk.
5. Clicking **Clear Logs** resets `SecurityEvent.totalEventCounter`, clears the file, and writes a fresh `LOGS_CLEARED` audit entry.

### Process F: Multithreaded Attack Simulations

Each **Simulate ... (N Threads)** button sends a `POST /api/simulate/*` request to `WebServer`, which calls `AttackSimulator`:

```text
Button Click → POST /api/simulate/<type> → AttackSimulator
  ├─► Creates N Thread objects with Runnable tasks
  ├─► Calls thread.start() on all N threads (they run concurrently!)
  ├─► Each thread calls synchronized backend methods (LoginService / SecurityLogManager)
  ├─► Calls thread.join() to wait until all N threads finish
  └─► Returns JSON summary showing each thread's exact name, action, and outcome
```

Why `synchronized` matters here (great viva talking point!):
- In **Mass Registration (4 threads)**, without `synchronized`, all 4 threads could read `count == 0` simultaneously and bypass the max-2 limit (race condition). With `synchronized`, **strictly 2 succeed**, the 3rd auto-blocks the IP, and the 4th is rejected as blocked.
- In **Brute-Force (3 threads)**, interleaved threads (`Thread-1`, `Thread-3`, `Thread-2`) still count `1/3 → 2/3 → 3/3 (LOCKED)` accurately.
- In **Concurrent Logging (5 threads)**, all 10 writes to `data/security_logs.txt` remain clean with **0 corrupted lines**.

### Process G: Frontend ↔ Backend Communication

```text
Browser (index.html)
  │  fetch("/api/login", POST form-encoded body)
  ▼
WebServer (Java HttpServer on 127.0.0.1:8080)
  │  URLDecoder parses parameters → calls LoginService / AttackSimulator
  ▼
JSON Response returned to browser
  │
  ▼
Browser calls GET /api/state → updates metrics, tables, alerts & logs
```

---

## 5. API Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/` or `/index.html` | Serves the single-file frontend (`index.html`). |
| `GET` | `/api/state` | Returns complete JSON snapshot (metrics, users, IP registration counts, IP risk statuses, active modules, threat alerts, recent logs). |
| `POST` | `/api/login` | Body: `username`, `password`, `ip` — Simulates a login attempt and runs threat detectors. |
| `POST` | `/api/register` | Body: `username`, `password`, `ip` — Registers an account (max 2/IP; auto-blocks IP above 2). |
| `POST` | `/api/ip/block` | Body: `ip`, `reason` — Manually adds an IP to the blocklist. |
| `POST` | `/api/ip/unblock` | Body: `ip` — Removes an IP from the blocklist and resets its failure counter. |
| `POST` | `/api/user/unlock` | Body: `username` — Unlocks a locked account and resets its failed attempts to `0`. |
| `GET` | `/api/users/raw` | Returns raw contents of `data/users.txt`. |
| `GET` | `/api/logs/raw` | Returns raw contents of `data/security_logs.txt`. |
| `POST` | `/api/logs/clear` | Clears `data/security_logs.txt`, resets the static counter, and logs `LOGS_CLEARED`. |
| `POST` | `/api/simulate/bruteforce` | Runs 3 concurrent login-attack threads against `student`. |
| `POST` | `/api/simulate/registration` | Runs 4 concurrent registration threads from one simulated IP. |
| `POST` | `/api/simulate/threats` | Runs 3 concurrent threat-detection threads. |
| `POST` | `/api/simulate/logs` | Runs 5 concurrent logging threads (10 events total). |

---

## 6. Demo Accounts & Simulated Watchlist IPs

| Username | Password | Initial Registered IP |
|----------|----------|-----------------------|
| `admin` | `admin123` | `10.0.0.1` |
| `zaid` | `java2026` | `10.0.0.2` |
| `student` | `pass123` | `10.0.0.3` |
| `analyst` | `shield99` | `10.0.0.4` |

*(Each demo user starts on a different simulated IP so testing `192.168.x.x` or `127.0.0.1` starts at `0/2` registrations.)*

**Simulated Watchlist IPs** (RFC 5737 documentation addresses):
- `203.0.113.50` — Simulated known botnet source (`TEST-NET-3`)
- `198.51.100.77` — Simulated credential-stuffing source (`TEST-NET-2`)
- `192.0.2.99` — Simulated proxy abuse source (`TEST-NET-1`)

---

## 7. OOPS & Java Concepts (Viva Quick Guide)

| Concept | File(s) | One-Line Explanation |
|---------|---------|----------------------|
| **Encapsulation** | `User`, `SecurityEvent` | Private fields accessed only through public getters, setters, and helper methods. |
| **Abstraction** | `ThreatDetector` | Abstract class defines `detect()` and `getRuleSummary()` without concrete detection logic. |
| **Inheritance** | `BruteForceDetector`, `SuspiciousIPDetector` | Extend `ThreatDetector` and reuse its shared fields and `SecurityModule` implementation. |
| **Interface** | `SecurityModule` | Shared contract implemented by login, detection, logging, and simulation modules. |
| **Polymorphism** | `LoginService`, `ThreatDetector` | Calling `detector.detect(...)` on base references invokes each subclass's own logic. |
| **Factory Pattern** | `DetectorFactory` | Centralizes creation of detector objects via `createDetector(type)`. |
| **Singleton Pattern** | `SecurityLogManager` | Private constructor + `getInstance()` ensures only one shared log manager exists. |
| **Collections** | `LoginService`, `SecurityLogManager`, `SuspiciousIPDetector` | `ArrayList` for events, detectors, and user order; `HashMap` for users, IP failures, IP registration counts, blocked IPs, and watchlist. |
| **Static Members** | `SecurityEvent`, `AttackSimulator` | Shared counters (`totalEventCounter`, `simulationRunCounter`) across all instances. |
| **Exception Handling** | `InvalidInputException`, `LoginService`, `SecurityLogManager`, `WebServer` | Custom checked exception for invalid input plus `try-catch` for `IOException` and `NumberFormatException`. |
| **File Handling** | `SecurityLogManager`, `LoginService` | `BufferedReader` / `BufferedWriter` persist `data/security_logs.txt` and `data/users.txt`. |
| **String Handling** | `LoginService`, `SecurityEvent`, `WebServer` | Validation, splitting IPv4 octets, delimiter sanitization, log parsing, and JSON escaping. |
| **Multithreading** | `AttackSimulator`, `WebServer`, `LoginService`, `SecurityLogManager` | Concurrent `Thread` execution (`start()` / `join()`) protected by `synchronized` methods. |

---

## 8. Troubleshooting

- **Port `8080` is already in use:** run `java -cp out Main 8081` and open `http://localhost:8081`.
- **Code edits don't show up:** recompile (`javac -d out src\*.java`), stop the old server (`Ctrl + C`), start it again (`java -cp out Main`), and refresh the browser.
- **`.class` file looks like garbage symbols:** that is normal binary bytecode in `out/`. Open the `.java` files inside `src/` instead. (Or install **Extension Pack for Java** in the IDE Extensions panel to auto-decompile `.class` files, or run `javap -c -p out\<ClassName>.class`.)
- **Want to reset users or logs:** stop the server and edit/clear `data/users.txt` or `data/security_logs.txt` (or use **Clear Logs** in the UI).
