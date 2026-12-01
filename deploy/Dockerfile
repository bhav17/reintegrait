# ReintegrAIt in the cloud (Render, or any host that builds a Dockerfile from this repo).
# Build context: the repo root. See deploy/README.md.
FROM python:3.12-slim

RUN apt-get update \
 && apt-get install -y --no-install-recommends ffmpeg \
 && rm -rf /var/lib/apt/lists/*

RUN useradd -m -u 1000 user
USER user
ENV HOME=/home/user PATH=/home/user/.local/bin:$PATH
RUN pip install --no-cache-dir --user anthropic

COPY --chown=user app/step1-client-note /home/user/app
WORKDIR /home/user/app

# Keys come from the host's environment settings: HF_TOKEN, ANTHROPIC_API_KEY, DEMO_PASSCODE.
# DAILY_AI_LIMIT caps real AI calls per day for all visitors together.
ENV HOST=0.0.0.0 PORT=10000 DAILY_AI_LIMIT=60
EXPOSE 10000
CMD ["python3", "backend/server.py"]
