# OSINT-Forensics Application Architecture

## 1. Project Overall
The **OSINT-Forensics** framework is an advanced Digital Forensics and Open-Source Intelligence (OSINT) tool designed to autonomously track, analyze, and mathematically visualize the digital footprints of targeted identities across the internet. Running entirely in an isolated Docker container, it integrates real-time web scraping, concurrent search heuristics, graph-theory mathematics, and deep-archival recovery to build a complete profile of a target.

## 2. Project Goal
The core goal of OSINT-Forensics is to provide a fully automated, **court-ready, and deterministic** investigation platform. It aims to eliminate human error and manual labor from open-source intelligence gathering by automatically tracing an identity across 150+ social platforms, extracting actionable metadata, mapping relationships, and instantly generating an auditable, cryptographic-backed PDF report that strictly adheres to forensic Chain of Custody standards.

## 3. Real-World Technology Problems Solved
- **"Ghost Profile" Recovery**: Suspects frequently delete their digital footprints (accounts, posts, entire profiles). This application solves this by programmatically traversing Wayback Machine and search engine caches (Google/Bing) to recover historical "ghost" data that is no longer visible on the live internet.
- **Data Integrity & Chain of Custody**: In digital forensics, screenshots and documents are often challenged in court as being easily manipulated. This framework solves this by autonomously calculating SHA-256 and MD5 cryptographic hashes of every piece of captured evidence, the generated Network Map, and the final PDF report itself, guaranteeing 100% data integrity.
- **Cross-Platform Identity Resolution**: Manually tracking a user across the web is tedious and prone to false positives. By using automated multi-threading and degree centrality algorithms, the application can definitively link a target's presence from their primary hub (e.g., a central blog) out to secondary nodes (X, Instagram, GitHub), providing analysts with a clear visualization of the suspect's digital ecosystem.

---

## 4. Environment Setup & Libraries Used

### **Environment Setup**
The framework is fully containerized using **Docker** and `docker-compose`. This guarantees a sterile, reproducible forensic environment regardless of the host operating system. The `RUN_OSINT_DOCKER.bat` launcher provides an interactive Terminal UI to seamlessly pass arguments into the container.

### **Core Libraries & Usage Reasons**
- **`selenium`**: Used for headless browser automation. It allows the application to dynamically render modern, JavaScript-heavy social media platforms and bypass basic bot-protections to scrape metadata and capture full-page forensic screenshots.
- **`beautifulsoup4`**: Used for HTML parsing. It rapidly digests the DOM trees retrieved by Selenium or Requests to run heuristic algorithms that extract Bios, Usernames, and Profile Picture URLs.
- **`networkx` & `matplotlib`**: Used for Social Network Analysis (SNA). `networkx` handles the heavy graph mathematics (Degree and Betweenness Centrality) to identify "influencer hubs", while `matplotlib` renders the mathematical graph into a high-res visual `.png` evidence map.
- **`fpdf`**: Used to compile the raw text, arrays, and generated visual maps into a standardized, multi-page Forensic PDF Report.
- **`requests`**: Used for lightweight, concurrent HTTP pinging across the 150+ platforms during the initial Live Web Dorking phase, ensuring maximum speed before invoking the heavy Selenium browser.
- **`hashlib`**: A built-in Python library essential for computing MD5 hashes to maintain the cryptographic Chain of Custody for the final generated artifacts.
- **`concurrent.futures`**: Used to implement a `ThreadPoolExecutor`, drastically reducing cross-platform discovery time from minutes to seconds via asynchronous tasking.
- **`difflib`**: A built-in library utilized by `scraper.py` to forensically compare historical HTML source snapshots line-by-line, detecting if a suspect altered or deleted their profile content since the previous scan.
- **`pandas`**: Used internally by the reporting engine to cleanly export heavy multidimensional graph logic and metadata into flattened raw `.csv` data dumps for external tool ingestion.

---

## 5. Full Application Structure & File Communication

| Directory / File | Description & Purpose | Communicates With (Data Flow) |
| :--- | :--- | :--- |
| **`RUN_OSINT_DOCKER.bat`** | The interactive Windows terminal launcher. Prompts user for a target and initiates the Docker container. | Passes target parameters to the Docker engine, which executes `main.py`. |
| **`main.py`** | The central orchestrator. Parses arguments, manages the execution pipeline, and styles the interactive UI outputs. | Initializes and commands `core/`, `analysis/`, and `reporting/` modules sequentially. |
| **`core/platforms.py`** | A static dictionary/registry of 150+ targetable social platforms and their URL schemas. | Read by `cache_hunter.py` to dictate *where* the engine should search. |
| **`core/cache_hunter.py`** | The Live Web Dorking & Archival engine. Concurrently queries all platforms for presence and checks archives. | Reads `platforms.py`. Passes "Found" URLs to `scraper.py` and raw data to `graph_engine.py`. |
| **`core/archiving.py`** | Utility module containing functions for deep historical archive queries (Wayback Machine). | Called heavily by `cache_hunter.py` during Phase 2. |
| **`core/scraper.py`** | The Selenium driver manager. Captures screenshots and scrapes deep profile metadata (Bio, Location). | Receives valid URLs from `main.py` (via `cache_hunter.py`). Outputs snapshots to `/evidence`. |
| **`analysis/graph_engine.py`** | The mathematical core. Constructs nodes and edges based on discovered identities and calculates central hubs. | Receives scraped data from `main.py`. Outputs computed centrality arrays to `visualizer.py`. |
| **`reporting/visualizer.py`** | Renders the network graph into a visual Network Map. | Receives `graph_engine.py` data. Outputs a `.png` to be consumed by `exporter.py`. |
| **`reporting/exporter.py`** | Compiles all data, metadata, and maps into the final PDF. Computes digital hashes for the Chain of Custody. | Receives all aggregated data from `main.py`. Outputs the final `.pdf` and `.md5` files to `/evidence`. |

---

## 6. Execution Sequence & Lifecycle

The following sequence details the exact chronological order of execution once the application begins running:

1. **Launcher Initialization**: The user opens `RUN_OSINT_DOCKER.bat`, inputs the target (e.g., `JohnDoe`), and the script spins up the isolated Docker container, passing the target into `main.py`.
2. **Interpreter Start**: `main.py` boots up, printing the stylized `OSINT FORENSICS - DOCKER LAUNCHER` interface. It parses the target and initiates the core classes (`SocialScraper`, `CacheHunter`, `GraphEngine`, `Exporter`, `Visualizer`).
3. **Phase 1: Target Metadata Extraction**: 
   - `main.py` asks `cache_hunter.py` to begin Live Web Dorking.
   - `cache_hunter.py` spawns 20 concurrent threads to rapidly ping all 150+ sites defined in `platforms.py`.
   - The interactive Terminal displays the Custom Deep Search Progress Bar.
   - For every successful hit, `main.py` commands `scraper.py` to boot Selenium, visit the live URL, extract deep profile metadata (Bios, Links), and save a forensic screenshot to the `evidence/` folder.
4. **Phase 2: Archival Ghost Recovery**:
   - `cache_hunter.py` loops back over the targets. For any missing or dead links, it interrogates `archiving.py` to hunt for historical snapshots on the Wayback Machine.
   - Ghost profiles are recovered and added to the intelligence pool.
5. **Neural Identity Linking**:
   - All extracted intelligence is fed into `graph_engine.py`. 
   - The engine plots the target, the platforms, and linked websites as nodes, applying Degree Centrality to determine primary hubs.
6. **Rendering Evidence Map**:
   - `visualizer.py` ingests the node data from the Graph Engine and plots a visual `Network_Map.png` file to a temporary system path.
7. **Change Tracking & Diffs (URL Mode)**:
   - If the target is a direct URL, `main.py` commands `scraper.track_changes()`.
   - `difflib` mathematically compares the newly captured HTML DOM against previous forensic snapshots from the `evidence/` folder. It outputs a `diff_[TIMESTAMP].txt` log exactly documenting any text the suspect deleted or modified.
8. **Forensic Report Generation (`exporter.py`)**:
   - `main.py` hands all data (Metadata, Graph Data, Archival Links, and Tracking Diffs) to `exporter.py`.
   - `exporter.py` formats the data using `fpdf`, excluding extraneous arrays, and structuring the report.
   - It ingests the temporary `Network_Map.png`, calculates its hash, embeds the map onto Page 19, creates the standalone `Network_Map_Hash_[TIMESTAMP].md5` file in `/evidence`, and instantly deletes the `.png`.
   - It calculates an internal cryptographic MD5 signature of the intelligence data and prints it onto the PDF's Chain of Custody page.
8. **Final PDF Hash & Application End**:
   - `exporter.py` finalizes and outputs the `Forensic_Report_[TIMESTAMP].pdf` to the `evidence/` folder.
   - Immediately after generation, it mathematically hashes the final `.pdf` binary file and creates the second standalone file: `Forensic_Report_[TIMESTAMP].md5`.
   - `main.py` finishes the Synthesis progress bar at 100% (ETA 0s), cleanly shuts down the Selenium WebDriver, prints "OSINT Investigation concluded", and the container cleanly exits back to the `.bat` prompt.
