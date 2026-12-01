# Gated Access, PAT Authentication, and Revocation Lifecycle

This diagram shows the full lifecycle for `ghcr.io/megamanics/ghes-loadgen`: private scoping, direct per-user GHCR package `Read` access (with repository inheritance disconnected — zero repository access and no organization membership required, or an offline `.tar.gz` fallback), operator-owned expiring classic `read:packages` PAT login, digest-pinned execution against non-production GHES, and dual closeout teardown.

```mermaid
flowchart LR
  classDef user fill:#0d419d,stroke:#58a6ff,stroke-width:2px,color:#ffffff
  classDef owner fill:#6e40c9,stroke:#bc8cff,stroke-width:2px,color:#ffffff
  classDef registry fill:#1b4721,stroke:#3fb950,stroke-width:2px,color:#ffffff
  classDef runner fill:#5a3e00,stroke:#d29922,stroke-width:2px,color:#ffffff
  classDef revoke fill:#6e1a1a,stroke:#f85149,stroke-width:2px,color:#ffffff

  subgraph S1["1. Scope"]
    A["Request access<br/>privately"]:::user
    B["Confirm non-prod target<br/>& test window"]:::owner
    A --> B
  end

  subgraph S2["2. Grant & PAT"]
    C["Grant named account<br/>package Read only"]:::owner
    D["Create expiring<br/>read:packages PAT"]:::user
    B --> C --> D
  end

  subgraph S3["3. Pull & Run"]
    E["docker login ghcr.io<br/>--password-stdin"]:::registry
    F["Pull digest-pinned<br/>linux/amd64 image"]:::registry
    G["Check reachability & TLS<br/>with direct-probe"]:::runner
    H["Run bounded load &<br/>collect HTML report"]:::runner
    D --> E --> F --> G --> H
  end

  subgraph S4["4. Closeout"]
    I["Delete PAT & run<br/>docker logout ghcr.io"]:::revoke
    J["Remove local image<br/>& workspace files"]:::revoke
    K["Revoke package Read<br/>in Manage access"]:::revoke
    H --> I --> J --> K
  end
```

## Key Security Controls

| Stage | Control | Why it matters |
|---|---|---|
| **Scoping** | Private intake routing (plus disabling public Issues if desired) | Keeps hostnames, private IPs, and topologies off public issues. |
| **Access Grant** | Direct per-user package `Read` with repository inheritance disconnected (or offline `.tar.gz` when `ghcr.io` egress is blocked) | Grants pull access to the private container without exposing repositories, adding org membership, or sharing static tokens. |
| **Client Auth** | Operator-owned expiring classic `read:packages` PAT | Least-privilege pull scope with a built-in expiration date. |
| **Image Pinning** | Digest-pinned `linux/amd64` pull (`@sha256:...`) | Reproducible runs against an exact verified image digest. |
| **Closeout** | Dual teardown (operator deletes PAT, logs out, clears local artifacts & target test objects; maintainer revokes window-scoped grants) | Clears local credentials/files and stops future authorized pulls. |
