# PRD: HomeBase MVP

## Overview

### One-line Summary
A private, self-hosted file storage service running on a home laptop server, letting a small group of people upload, organize and download their files from anywhere.

### Background
Commercial cloud storage charges monthly fees, caps free space, and keeps personal files on third-party servers. An unused 2018 laptop with a 1 TB SSD can provide private storage at no ongoing cost. HomeBase turns that laptop into a Google Drive–style service that stays in the owner's control and is reachable outside the home network.

The project is also a portfolio piece. It should show product thinking (a clearly scoped MVP) and solid engineering (chunked uploads, data integrity, secure remote access) rather than breadth of features.

## User Stories

### Primary Users
- **Owner (admin)**: The person who runs the server and monitors storage use. For the MVP, the owner is the only user.
- **Members** (post-MVP): A small number of invited people (up to about 5) who store and retrieve their own files.

Public sign-up is not offered. The MVP is built for one user, but every file and folder belongs to an account from the start, so members can be added later without restructuring data.

### User Stories
```
As a member
I want to upload large files from my browser and see their progress
So that I can back up photos and documents without a special app

As a member
I want an interrupted upload to continue where it stopped
So that a dropped connection doesn't force me to start a large file over

As a member
I want to organize my files into folders
So that I can find things later

As a member
I want to download any of my files from outside my home network
So that my files are available wherever I am

As a member
I want my files to be visible only to me
So that I can store personal documents safely

As the owner
I want to create and remove member accounts
So that I control who can use the server

As the owner
I want to see how much disk space is used and how much is left
So that I know before the server fills up
```

### Use Cases
1. A member uploads a 4 GB folder of vacation photos from a laptop at home, closes the lid halfway through, and resumes the upload later.
2. A member at work downloads a tax document they uploaded the month before.
3. The server loses power during an upload. After power returns, already-stored files are intact and the interrupted upload can be resumed or restarted.

### User Journey

```mermaid
journey
    title Member stores and retrieves a file
    section Get access
      Member logs in: 4: Member
    section Store
      Create a folder: 4: Member
      Upload files with progress: 4: Member
      Resume after interruption: 3: Member
    section Retrieve
      Browse folders: 5: Member
      Download a file remotely: 5: Member
```

## Functional Requirements

### Must Have (MVP)
- [ ] **R1: Log in and out**
  - AC: Given an existing account, when the member enters a valid username and password, then they reach their home folder. Given an invalid password, then they see an error and no session is created.
  - AC: When the member logs out, their session ends and protected pages redirect to login.
- [ ] **R2: Owner account setup**
  - AC: The owner's account is created once during server setup (for example, with a setup command). No account management screen is needed for the MVP.
- [ ] **R3: Folders**
  - AC: A member can create, rename and delete folders, including nested folders. Deleting a folder that has contents requires confirmation.
- [ ] **R4: Browse files**
  - AC: Opening a folder shows its subfolders and files with name, size and upload date.
- [ ] **R5: Upload with progress**
  - AC: A member can select one or more files of up to 10 GB each and see per-file progress. A file over 10 GB is rejected before the upload starts, with a clear message. When an upload finishes, the file appears in the current folder.
- [ ] **R6: Resumable upload**
  - AC: Given an upload interrupted by a network drop, a closed tab or a server restart, when the member uploads the same file to the same folder again, then only the missing parts are sent.
- [ ] **R7: Download**
  - AC: A member can download any of their files. The downloaded file is byte-for-byte identical to the original (verified by SHA-256 in testing).
- [ ] **R8: Rename and delete files**
  - AC: A member can rename and delete their files. Deletion is permanent and requires confirmation. Deleted files no longer appear and their disk space is freed.
- [ ] **R9: Private by default**
  - AC: A member cannot list, download, rename or delete another member's files or folders, even by guessing IDs.
- [ ] **R10: Remote access**
  - AC: All features work over an encrypted connection from outside the home network without opening ports on the home router. For the MVP this is a private network (Tailscale); a public domain through Cloudflare Tunnel may be added later.
- [ ] **R11: Storage usage**
  - AC: Members see how much space they use. The owner also sees total disk used and free.

### Nice to Have
**Should have** (next after MVP):
- [ ] Invite members: the owner creates and deletes member accounts from the app
- [ ] Move files and folders between folders
- [ ] Search by file name
- [ ] Drag-and-drop upload
- [ ] Trash with restore, instead of immediate permanent deletion
- [ ] Image thumbnails and in-browser preview for images and PDFs
- [ ] **Verify and scrub stored files**
  - AC: The owner can run a verify check on any file. The server re-hashes each stored chunk, compares it with the SHA-256 recorded at upload, and reports pass or fail per chunk.
  - AC: A scheduled scrub runs the same check on every stored file (weekly by default) as a low-priority background job, and the owner sees the result of the last run.
  - AC: When a download reads a chunk whose hash does not match, the download stops with a clear "file is corrupted" error. Corrupted bytes are never served.

**Could have** (later):
- [ ] Share links for a file or folder, with optional expiry
- [ ] Per-member storage quotas
- [ ] AI features using local models: search by meaning, document summaries, automatic tags, chat with stored files (see the AI Inference Domain section of the planning doc)

### Out of Scope
- **Desktop or mobile sync clients**: browser-only for the MVP. Sync clients are a separate product's worth of work.
- **File version history**: adds significant storage and complexity for little MVP value.
- **Real-time collaborative editing**: not a file storage feature.
- **Public sign-up**: the server is for the owner and, later, invited users only.
- **Multiple servers or replication**: one laptop is the deployment target.
- **Large hosted AI models**: the hardware cannot run them. Only small local models are considered, after the MVP.

### Scope Boundary

```mermaid
flowchart LR
    subgraph MVP["MVP (Must)"]
        A[Login / logout]
        B[Owner account setup]
        C[Folders]
        D[Upload with progress + resume]
        E[Download]
        F[Rename / delete]
        G[Private by default]
        H[Remote HTTPS access]
        I[Storage usage]
    end
    subgraph Next["Post-MVP (Should / Could)"]
        T[Invite members]
        J[Move, search, drag-and-drop]
        K[Trash and restore]
        L[Previews and thumbnails]
        V[Verify and scrub]
        M[Share links, quotas]
        N[Local AI features]
    end
    subgraph Out["Out of Scope"]
        O[Sync clients]
        P[Version history]
        Q[Collaborative editing]
        R[Public sign-up]
        S[Multi-server]
    end
```

## Non-Functional Requirements

### Performance
- Response Time: Opening a folder with up to 1,000 items shows results in under 1 second on the home network.
- Throughput: Uploads and downloads are limited by the network connection, not the server. On the home network, a 1 GB file transfers in under 2 minutes.
- Concurrency: Supports 3 simultaneous uploads for the MVP's single user. The design should not prevent supporting about 5 users later.

### Reliability
- Availability: Best effort, as a home server. The service starts by itself after a reboot or power loss without manual steps beyond powering the machine on.
- Data integrity: No stored file is ever corrupted by a power loss or crash. A file appears in a folder only after it has been fully received and its checksum verified.
- Error Rate: Failed uploads are reported to the user and can be retried. No failure is silent.

### Security
- All remote traffic is encrypted (Tailscale for the MVP; HTTPS if a public domain is added).
- Passwords are stored only as salted hashes, never in plain text.
- Sessions expire after a period of inactivity.
- Every file and folder request is checked against the signed-in user's ownership (R9).
- No ports are opened on the home router.

### Scalability
- Designed for one server and up to 1 TB of data, with one user in the MVP and about 5 later.
- The data model should allow adding sharing, quotas and AI-generated metadata (tags, summaries, embeddings) later without restructuring existing data.

### Accessibility
- Compliance standard: WCAG 2.1 AA.
- Target assistive technologies: keyboard-only use and screen readers for all MVP features.
- Platform requirements: current desktop Chrome, Firefox and Safari, plus mobile Safari and Chrome at phone width.
- Known constraints: none identified yet.

## Success Criteria

### Quantitative Metrics
1. A 5 GB file uploads successfully from outside the home network over Tailscale, and downloads with a matching SHA-256 checksum.
2. In 10 power-cut tests (unplugging the server mid-upload), 0 previously stored files are corrupted, and every interrupted upload can be resumed or restarted.
3. An upload interrupted at 50% resumes without re-sending the parts already received.
4. Automated tests with two test accounts confirm that one account cannot access another account's files through any endpoint.

### Qualitative Metrics
1. A first-time user can log in, create a folder, upload a file and download it again without instructions.
2. The owner uses HomeBase for their own files for at least two weeks after launch.

### UI Quality Metrics
1. Every MVP action can be completed using only the keyboard.
2. An automated accessibility audit (Lighthouse or axe) reports no serious or critical issues on the MVP screens.

## Technical Considerations

### Dependencies
- The home server laptop (see the Server Hardware Profile section of the planning doc).
- Tailscale (free personal plan) for remote access in the MVP. A Cloudflare Tunnel with a domain name (about $10–15 a year) is optional later, for a public demo link.
- The home internet connection. Its upload speed limits remote downloads.

### Constraints
- Single 2018 laptop: 16 GB RAM, 1 TB SSD, GTX 1050, no battery.
- The battery is removed, so any loss of AC power is an immediate hard shutdown.
- Two developers working part time.

### Assumptions
- Members use a modern web browser. No native apps are needed for the MVP.
- One user for the MVP; about 5 later is enough for the target audience.
- The home connection's upload speed is acceptable for remote downloads. This needs to be measured.

### Risks and Mitigation
| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Power loss corrupts files or database | High | Medium | UPS; files committed only after checksum verification; database crash-safety settings left on |
| Stored data silently corrupts on disk (bit rot) | High | Low | SHA-256 recorded per chunk; verify and scheduled scrub (Should have) detect it; btrfs or ZFS filesystem checksums as a second layer |
| Single SSD fails and all data is lost | High | Low | Document that HomeBase is not a backup on its own; add an external backup in a later phase |
| Scope creep (sharing, AI) delays the MVP | Medium | High | Hold to this PRD's Must list; anything else waits until after launch |
| Laptop overheats with the lid closed | Medium | Medium | Raise the laptop for airflow; monitor temperatures |
| Slow home upload speed makes remote downloads frustrating | Medium | Medium | Measure early; set expectations in the success criteria |

## Undetermined Items

None remaining.

Resolved: maximum file size is 10 GB; one user (the owner) for the MVP; delete is permanent, with trash in Should have; the two-developer split in the planning doc stays; remote access in the MVP is through Tailscale. Public exposure (a domain, plus a Cloudflare Tunnel or a hardened open port) is reconsidered after the MVP's security has been tested.

*Discuss with user until this section is empty, then delete after confirmation*

## Appendix

### References
- [Project planning doc](../guides/en/projectplanning.md)
- [API contracts](../../API_CONTRACTS.md)

### Glossary
- **Owner**: The person who runs the HomeBase server and manages accounts.
- **Member**: A user with an account created by the owner (post-MVP).
- **Chunk**: A piece of a large file, uploaded separately so transfers can resume after interruption.
- **SHA-256 checksum**: A fingerprint of a file's contents, used to confirm the file was not changed or damaged.
- **Scrub**: A background job that re-reads every stored file and checks it against its recorded checksum, to find corruption before someone needs the file.
- **Cloudflare Tunnel**: A service that makes the home server reachable from the internet without opening router ports.
- **Tailscale**: A service that connects your own devices on a private encrypted network, so the server is reachable remotely without being on the public internet.
