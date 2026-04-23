This wiki provides a comprehensive technical overview of the NexU ERP platform, including architecture, data management, and UI design standards.

---

## 1. Architecture Overview

NexU follows a decoupled architecture designed for high availability and premium performance.

### Frontend
- **React 19:** Powered by Vite for ultra-fast development and build cycles.
- **Design System:** Custom-built vanilla CSS implementation for high-performance glassmorphism blurs.
- **State Management:** TanStack Query for asynchronous data synchronization.
- **Animations:** GSAP for smooth UI transitions and micro-interactions.
- **Scrolling:** Lenis inertial scrolling with programmatic lock-control for overlays.

### Backend
- **Rust (Axum):** A high-performance web framework designed for safety and speed.
- **Concurrency:** Fully asynchronous architecture leveraging the Tokio runtime.
- **Database Driver:** Native Scylla-rust-driver for direct, low-latency communication with the database cluster.

### Infrastructure
- **ScyllaDB:** A 3-node cluster for massive data throughput and high availability.
- **MinIO:** S3-compatible private cloud storage for all binary assets (PDFs, images).
- **Meilisearch:** Lightning-fast search indexing for resource discovery and student lookups.
- **PostgreSQL:** Reliable relational store for core user authentication and profile metadata.

---

## 2. Database Schema (ScyllaDB)

The `nexu` keyspace handles the majority of the high-throughput operations.

### attendance
- **partition_key:** student_id (uuid)
- **clustering_key:** date (date)
- **fields:** subject (text), status (text), marked_by (uuid)

### resources
- **partition_key:** subject (text)
- **clustering_key:** resource_id (uuid)
- **fields:** title (text), file_key (text), uploaded_by (uuid), created_at (timestamp)

### sessions
- **partition_key:** token (text)
- **fields:** user_id (uuid), expires_at (timestamp)

---

## 3. UI Design System

The NexU design language, "Campus OS," focuses on depth, focus, and minimalist aesthetics.

### Visual Tokens
- **Background:** #04070d (Coal Black)
- **Primary Accent:** #ff6a41 (Vivid Orange)
- **Secondary Accent:** #ffd34f (Vivid Yellow)

### Glassmorphism Standards
To maintain consistency, all glass elements must adhere to the following CSS tokens:
- **Backdrop Blur:** 12px
- **Saturation:** 160%
- **Background Transparency:** rgba(255, 255, 255, 0.03)
- **Border Clarity:** 1px solid rgba(255, 255, 255, 0.12)

### Component Logic
- **Spotlight Tracking:** Feature cards track the cursor position to update CSS variables (`--mouse-x`, `--mouse-y`), creating a dynamic spotlight effect.
- **Scroll Hijacking Prevention:** When a PDF viewer or modal is active, the global scroll is paused via the Lenis instance to maintain user context.

---

## 4. Deployment and Operations

### Environment Configuration
The system requires several key environment variables for full functionality:
- `SCYLLA_URI`: Comma-separated list of nodes (e.g., 127.0.0.1:9042).
- `MINIO_ENDPOINT`: The S3 storage API endpoint.
- `DATABASE_URL`: PostgreSQL connection string.

### Bootstrap Sequence
During startup, the Rust backend performs the following:
1. Waits for ScyllaDB nodes to reach "Up/Normal" status.
2. Automatically migrates/creates the `nexu` keyspace and necessary tables.
3. Initializes S3 bucket connections and Meilisearch indexes.

---

## 5. Licensing and Legal

NEXU is proprietary software. Strictly for private use only. Unauthorized copying, distribution, or reverse engineering of the frontend or backend logic is strictly prohibited and will lead to legal consequences.

for more info look at the docs folder it got all the information

<img width="995" height="1280" alt="NEXU" src="https://github.com/user-attachments/assets/f58d57f6-4473-4b8b-bace-73e91bf5ba6a" />

from team Xena-devs