# cfd·dev 공용 이미지 (컨테이너 환경은 각자 격리, 홈은 컨테이너별 호스트 폴더)
# CUDA 13.4 는 호스트 드라이버 R615 이상 필요 (nvidia-smi 의 "CUDA Version" ≥ 13.4).
# 드라이버보다 새 CUDA 로 빌드하면 Numba/CuPy 가 런타임에 만든 PTX 를 드라이버가 못 읽는다
FROM nvidia/cuda:13.4.3-devel-ubuntu24.04

ENV DEBIAN_FRONTEND=noninteractive

# ============================================
# 시스템 패키지
# ============================================
RUN apt update && apt install -y \
    openssh-server sudo nano vim curl wget git unzip \
    build-essential cmake ca-certificates \
    python3.12 python3-pip python3-venv \
    htop tmux jq fzf ripgrep \
    bubblewrap \
    postgresql-client \
    net-tools iputils-ping dnsutils \
    locales tzdata \
    && ln -sf /usr/bin/python3 /usr/bin/python \
    && ln -sf /usr/bin/pip3 /usr/bin/pip \
    && rm -rf /var/lib/apt/lists/*
RUN echo '[global]\nbreak-system-packages = true' > /etc/pip.conf

# ============================================
# 한글 로케일 + 서울 타임존
# ============================================
RUN locale-gen ko_KR.UTF-8 \
    && ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime
ENV LANG=ko_KR.UTF-8
ENV LC_ALL=ko_KR.UTF-8
# ENV는 docker exec에만 전달되고 sshd가 만드는 SSH 세션에는 넘어가지 않는다.
# LANG을 안 보내는 클라이언트(Termius 등)는 ASCII 로케일이 되어 tmux가 한글을 '_'로 그리므로
# sshd PAM이 읽는 /etc/default/locale에도 같은 값을 기록한다 (잘못된 값이면 빌드 실패)
RUN update-locale LANG="${LANG}"

# ============================================
# nvm + Node.js LTS
# ============================================
ENV NVM_DIR=/usr/local/nvm
RUN mkdir -p $NVM_DIR \
    && curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.8/install.sh | bash \
    && . $NVM_DIR/nvm.sh \
    && nvm install --lts \
    && nvm alias default lts/* \
    && ln -sf $(ls -td $NVM_DIR/versions/node/v* | head -1) $NVM_DIR/versions/node/default \
    && npm install -g npm@latest \
    && npm install -g pnpm yarn typescript
ENV PATH=$NVM_DIR/versions/node/default/bin:$PATH

# ============================================
# Python 패키지
# ============================================
# 목록은 requirements.txt, 전체 판본 잠금은 constraints.txt
# --ignore-installed: apt 가 설치한 파이썬 패키지는 pip 가 제거하지 못해 설치가 실패한다
COPY requirements.txt constraints.txt /tmp/
RUN pip install --no-cache-dir --ignore-installed \
    -r /tmp/requirements.txt -c /tmp/constraints.txt \
    && rm /tmp/requirements.txt /tmp/constraints.txt

# ============================================
# Playwright 의존성 + Chromium
# ============================================
# 기본 경로(/root/.cache)는 일반 계정이 못 찾으므로 공용 경로에 설치한다.
# ENV 는 SSH 세션에 넘어가지 않으므로 sshd PAM 이 읽는 /etc/environment 에도 기록한다
RUN apt update && apt install -y \
    libnss3 libatk1.0-0 libatk-bridge2.0-0 \
    libcups2 libdrm2 libxkbcommon0 libxcomposite1 \
    libxdamage1 libxrandr2 libgbm1 libasound2t64 \
    libpango-1.0-0 libcairo2 libxfixes3 \
    && rm -rf /var/lib/apt/lists/*
ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright
RUN playwright install chromium \
    && echo "PLAYWRIGHT_BROWSERS_PATH=${PLAYWRIGHT_BROWSERS_PATH}" >> /etc/environment

# ============================================
# Supabase CLI + GitHub CLI
# ============================================
RUN curl -fsSL https://github.com/supabase/cli/releases/latest/download/supabase_linux_amd64.tar.gz | tar -xz -C /usr/local/bin
RUN curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg \
    && chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
    && apt update && apt install -y gh \
    && rm -rf /var/lib/apt/lists/*

# ============================================
# 셸 환경 (nvm·CUDA 경로)
# ============================================
# ENV 는 SSH 세션에 넘어가지 않으므로 셸 시작 파일에 기록한다.
# 홈의 ~/.bashrc 가 아니라 시스템 파일에 둔다 → 호스트에 보존된 예전 홈에도 이미지 변경이 반영된다
RUN printf '%s\n' \
    'export NVM_DIR=/usr/local/nvm' \
    '[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"' \
    'export PATH=/usr/local/cuda/bin:$PATH' \
    'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' \
    >> /etc/bash.bashrc

# ============================================
# 사용자 생성 + 설정
# ============================================
ARG USERNAME=user
ARG UID=2000
ARG GID=2000
# 비밀번호는 빌드 비밀값(compose secrets: user_password ← .env PASSWORD)으로 받는다.
# ARG 로 받으면 값이 이미지 이력(docker history)에 평문으로 남는다
RUN --mount=type=secret,id=user_password,required=true \
    existing_user=$(getent passwd ${UID} | cut -d: -f1 || true); \
    [ -n "$existing_user" ] && userdel -r "$existing_user" || true; \
    existing_group=$(getent group ${GID} | cut -d: -f1 || true); \
    [ -n "$existing_group" ] && groupdel "$existing_group" || true; \
    groupadd -g ${GID} ${USERNAME} || true; \
    useradd -m -s /bin/bash -u ${UID} -g ${GID} ${USERNAME} \
    && echo "${USERNAME}:$(cat /run/secrets/user_password)" | chpasswd \
    && usermod -aG sudo ${USERNAME} \
    && su - ${USERNAME} -c "git config --global --add safe.directory /workspace && git config --global core.quotePath false" \
    && echo "set -g mouse on" > /home/${USERNAME}/.tmux.conf \
    && chown ${USERNAME}:${USERNAME} /home/${USERNAME}/.tmux.conf \
    && echo 'export PATH="$HOME/.local/bin:$PATH"' >> /home/${USERNAME}/.bashrc \
    && chown -R ${USERNAME}:${USERNAME} /usr/local/nvm

# ============================================
# Claude Code + OpenAI Codex
# ============================================
RUN su - ${USERNAME} -c "curl -fsSL https://claude.ai/install.sh | bash"
RUN su - ${USERNAME} -c ". /usr/local/nvm/nvm.sh && npm install -g @openai/codex"

# ============================================
# 추가 도구 (2026-09 컨테이너 안에서 수동 설치하던 것을 이미지에 고정)
# ============================================
# 문서/미디어 처리: pandoc·latexdiff(TeX), poppler-utils·qpdf(PDF), imagemagick·librsvg2-bin(이미지), ffmpeg
# 한글 폰트: pandoc HTML·imagemagick·rsvg·Chromium 출력에서 한글이 네모로 깨지지 않도록
# GPU 모니터링: nvtop
# 오피스 문서 생성·변환: libreoffice(writer/calc/impress), 전역 npm docx·pptxgenjs·react 계열·sharp·playwright
#   (2026-10 컨테이너 안에서 수동 설치하던 것)
RUN apt update && apt install -y \
    ffmpeg imagemagick librsvg2-bin \
    pandoc latexdiff \
    poppler-utils qpdf \
    fonts-nanum fonts-noto-cjk \
    nvtop zip unzip \
    libreoffice-writer libreoffice-calc libreoffice-impress \
    && rm -rf /var/lib/apt/lists/*
RUN su - ${USERNAME} -c ". /usr/local/nvm/nvm.sh && npm install -g @google/gemini-cli"
RUN su - ${USERNAME} -c ". /usr/local/nvm/nvm.sh && npm install -g docx pptxgenjs react react-dom react-icons sharp playwright"

# 홈 디렉토리 초기 파일 백업 (bind mount 시 복원용)
RUN mkdir -p /etc/docker-home-init && cp -a /home/${USERNAME} /etc/docker-home-init/

# ============================================
# SSH 설정
# ============================================
RUN mkdir -p /run/sshd \
    && sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin no/' /etc/ssh/sshd_config \
    && sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config
# 브루트포스 대응 설정 (컨테이너 안에서 수동으로 넣었던 50-hardening.conf 를 이미지에 고정)
COPY sshd-hardening.conf /etc/ssh/sshd_config.d/50-hardening.conf
RUN echo "AllowUsers ${USERNAME}" >> /etc/ssh/sshd_config.d/50-hardening.conf

# tmux 공용 설정 (휠 스크롤 속도). 홈은 호스트 보존이라 ~/.tmux.conf로는 기존 사용자에 반영 안 됨
COPY tmux.conf /etc/tmux.conf

# ============================================
# 작업 디렉토리
# ============================================
WORKDIR /workspace
RUN chown -R ${USERNAME}:${USERNAME} /workspace

COPY entrypoint.sh /usr/local/bin/entrypoint.sh

EXPOSE 22 5001-5009 5011-5019

ENTRYPOINT ["entrypoint.sh"]
# -e: 컨테이너에 syslog 가 없으므로 sshd 로그를 표준 에러로 내보내 `docker logs <컨테이너>` 로 본다
CMD ["/usr/sbin/sshd", "-D", "-e"]
