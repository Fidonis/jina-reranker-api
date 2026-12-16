# syntax=docker/dockerfile:1

# Both stages start from one base, pinned by the digest of its multi-platform
# index (Debian 13.8), so the exact package versions below stay installable.

# ---- builder: resolve and install dependencies into an isolated venv ----
FROM python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016 AS builder

# Pinned uv release so dependency resolution is reproducible across rebuilds.
COPY --from=ghcr.io/astral-sh/uv:0.9.24 /uv /usr/local/bin/uv

# UV_LINK_MODE=copy avoids hardlink warnings when the cache and target differ.
# UV_PYTHON_DOWNLOADS=never forces use of the interpreter from the base image.
ENV UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never \
    UV_PROJECT_ENVIRONMENT=/opt/venv

WORKDIR /build

# Copy only the dependency manifests first so this layer stays cached when
# application code changes but dependencies do not.
COPY src/pyproject.toml src/uv.lock ./

# --frozen fails the build if uv.lock is out of sync with pyproject.toml,
# guaranteeing the image is built against pinned, reproducible versions.
RUN uv sync --frozen --no-dev

# ---- runtime: minimal image with just the venv and the application code ----
FROM python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016 AS runtime

# Debian security fixes the pinned base does not carry yet, taken as the exact
# fixed versions from the Debian archive (no other package is added or upgraded):
#   CVE-2026-124851 libzstd1 1.5.7+dfsg-1+deb13u1
#   CVE-2026-136270 libc6, libc-bin 2.41-12+deb13u6
#   CVE-2026-107494, CVE-2026-124709 libssl3t64, openssl,
#                   openssl-provider-legacy 3.5.10-1~deb13u1
#   CVE-2026-150246 passwd, login.defs 1:4.17.5-0+deb13u1
# Drop a line once the pinned base carries its fix.
RUN apt-get update \
    && apt-get install --yes --no-install-recommends --only-upgrade \
        libzstd1=1.5.7+dfsg-1+deb13u1 \
        libc6=2.41-12+deb13u6 \
        libc-bin=2.41-12+deb13u6 \
        libssl3t64=3.5.10-1~deb13u1 \
        openssl=3.5.10-1~deb13u1 \
        openssl-provider-legacy=3.5.10-1~deb13u1 \
        passwd=1:4.17.5-0+deb13u1 \
        login.defs=1:4.17.5-0+deb13u1 \
    && rm -rf /var/lib/apt/lists/*

# PATH puts the venv first; the two PYTHON* vars keep the container quiet and
# stateless (no .pyc files, unbuffered stdout for predictable log capture).
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PATH="/opt/venv/bin:$PATH"

# The service needs no root capabilities; run it as an unprivileged user.
RUN groupadd --system app \
    && useradd --system --gid app --home-dir /app --shell /usr/sbin/nologin app

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY src/ /app/

USER app

# Uvicorn bind port (see PORT in docker/.env.example).
EXPOSE 8000

# /health is unauthenticated. sh -c lets the healthcheck read PORT at runtime
# so the check stays correct when the port is changed via docker/.env.
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["sh", "-c", "python -c 'import urllib.request,os,sys; sys.exit(0 if urllib.request.urlopen(\"http://localhost:\"+os.environ.get(\"PORT\",\"8000\")+\"/health\",timeout=3).status==200 else 1)'"]

# main.py uses a top-level `from config import ...`, so run from /app.
CMD ["python", "main.py"]
